# Issue worker bots: design

Status: build steps 1 to 3 are live. Step 4a (gates and plan approval) is on main behind `approval_live`. Step 4b (coding and draft PRs) is built and tested with fakes, behind `coding_live`, with `kennylhilljr/ecc-customization` as the pilot; it has not run live. Kenny's answers to the open questions are under "Decisions (2026-10-29)".

## Goal

When an issue is opened in one of Kenny's repositories, a bot picks it up, works out what to do, writes the code, and opens a pull request, all under a bot identity. The expensive models do the thinking; cheaper models do the typing once the plan is clear. Claude and Codex each get a worker bot, and every pull request a worker opens is reviewed by the other agent's review bot from `pr-review-bots`.

## What already exists

Most of the machinery is already in [openclaw-ecc-orchestrator](https://github.com/kennylhilljr/openclaw-ecc-orchestrator). These bots should drive it, not rebuild it.

| Need | Already there |
| --- | --- |
| Turn a plan into checked work units | Plan documents with units, file scopes and acceptance commands; `lint-plan` rejects bad plans (PR 15) |
| Pick a model by difficulty | Routing classifies each unit into Tier 0, 1 or 2 from its traits and paths, then picks the cheapest healthy runner and model for that tier from `policy.cli_models` |
| Use a bigger model only when needed | The escalation controller moves a unit up one tier after an objective failure (tests fail), within the unit's cost and time budget |
| Keep work isolated | Each unit runs in its own Git worktree |
| Stop on quota or outages | The circuit breaker takes a failing runner out of selection |
| Independent review of risky work | Tier 2 and high-risk units need a reviewer from a different model family |
| Bot identities, tokens, pushes, cross-review | `pr-review-bots`: `prbot`, the watcher and the guard hooks |

What is missing is the front end: noticing issues, the analysis step, turning analysis into a plan, and opening the pull request as a bot.

## Identities

Two new GitHub Apps, separate from the review bots:

| | Claude worker | Codex worker |
| --- | --- | --- |
| App name | `claude-dev-gh` | `codex-dev-gh` |
| Does | Analyzes issues, writes code, opens PRs | Same |
| Reviewed by | `codex-pr-gh` | `claude-pr-gh` |
| Permissions | Contents, pull requests and issues: read and write | Same |

Keeping workers and reviewers apart means a pull request's author and its reviewer are visibly different accounts. The review bots keep contents write: agents working by hand still commit and push through `prbot git claude|codex`, and the `cross-review` skill depends on that.

Registration, tokens, Keychain storage and the bot commit identity all come from `prbot`. It needs one change: bot names are fixed to `claude` and `codex` today, and it would need to accept `claude-dev` and `codex-dev` as well.

## Which issues get picked up

Kenny's repositories are public, so anyone can open an issue. An issue's text goes into a model's prompt, so a stranger's issue is a prompt-injection risk. The bots act only on:

- issues opened by `kennylhilljr`, or
- issues where `kennylhilljr` adds the label `bot:work`.

Everything else is ignored. The text of an accepted issue is still treated as a task description, never as instructions that can change the bots' rules, tools or permissions.

Skipped as well: issues assigned to a person, issues labeled `bot:skip`, and repositories without a test command (there is no objective check for the coding step).

## Which agent takes an issue

1. A label `agent:claude` or `agent:codex` on the issue decides.
2. Otherwise the agent with quota left and a closed circuit breaker takes it. When both are available, alternate, so neither subscription runs out first.
3. The same agent does the analysis and the coding for one issue, so the pull request has a single author and the other agent can review it.

## The pipeline

```mermaid
flowchart LR
    ISSUE["Issue opened or labeled bot:work"] --> INTAKE["Intake watcher"]
    INTAKE --> ANALYZE["Analysis, strongest model"]
    ANALYZE --> ASK["Questions posted, label bot:needs-info"]
    ANALYZE --> PLAN["Plan document"]
    PLAN --> LINT["Clarity, lint-plan and policy gates"]
    LINT --> RED["Red check: acceptance fails before the change"]
    RED --> APPROVE["Plan approved by the other agent"]
    APPROVE --> RUN["Orchestrator run, cheapest fitting model"]
    RUN --> PR["Draft PR by the worker bot"]
    PR --> REVIEW["Cross-review by the other agent"]
    REVIEW --> FIX["One repair round on P0-P2 findings"]
    FIX --> REVIEW
    REVIEW --> MERGE["Gated squash merge by iwb"]
    REVIEW --> KENNY["Otherwise: bot:needs-kenny"]
```

### 1. Intake

A launchd job, like the review watcher, checks every 5 minutes for issues that qualify. It labels the issue `bot:analyzing`, comments once ("Picked up by claude-dev-gh"), and records the issue in a state file so restarts don't repeat work.

### 2. Analysis (expensive model, read-only)

The strongest model reads the issue, the repository and recent history, read-only, and returns exactly one of:

- **No code change.** The issue is a question, already done, or not a change to this repository. The bot says why and labels it `bot:no-code`. This answer is not allowed while a plan revision is pending (the latest approval comment says "Plan needs changes" and no newer plan exists): the planner and review bots' comments are this issue's own pipeline history, so the analysis must revise the plan or ask questions. A no-code answer then counts as an unusable answer; when the tries run out the issue gets `bot:needs-kenny`, and removing that label retries from analysis.
- **Questions.** The issue is ambiguous. The questions go through agentic clarification first (step 3); whatever is left is posted, the issue is labeled `bot:needs-info`, and a reply from Kenny restarts analysis.
- **A plan.** An orchestrator plan document: units, the files each unit may touch, acceptance commands that prove it done, declared traits (`mechanical`, `security`, `database` and so on), and dependencies between units.

The plan's summary is posted on the issue, so Kenny can see what the bot intends before code exists.

### 3. Clarity gate

This is what lets cheap models do the coding. A unit counts as clear when:

- `lint-plan` passes for the whole plan;
- every unit has at least one acceptance command;
- every unit names the files it may change, and they exist or are explicitly new;
- every unit has a `budget.maximum_cost_usd` above 0, since the orchestrator stops a unit whose cost has reached it and a unit starts at 0;
- the analysis left no open questions;
- the unit description says what to change, not only what is wrong.

Clear units start at Tier 0 or 1 and are coded by a cheap model. Units that fail the gate go back to analysis once with the specific failures; a second failure turns into questions on the issue.

**Agentic clarification.** Questions get one pass by an agent before they reach Kenny. The other family's strongest model (the same cross-family pairing as review) gets the issue, the repository and the questions, read-only, and answers what it can from the code, docs and issue history, citing the files it used. Answered questions go back into analysis as context. Only what it cannot answer is posted, and questions about intent or priority (what Kenny wants, rather than how the code works) always go to Kenny.

### 4. Approval, by an agent

No person approves plans. A plan runs when three checks pass, and none of them is done by the agent that wrote the plan.

1. **Deterministic gates.** The clarity gate above, the orchestrator's `lint-plan`, and a policy gate that no agent can override: no unit may touch secrets or credentials (`.env*`, `*.pem`, key files), agent instructions, settings or hooks (`AGENTS.md`, `CLAUDE.md`, `.claude/` except the repository's own skills, `.codex/`), `.github/workflows/`, deploy or release configuration named in the repository's policy, or files outside its own scope, and budgets must fit the caps. A plan that needs any of that is not approved; the issue gets `bot:blocked` with the reason and an OpenClaw attention event. Kenny can widen the policy per repository, never per plan.
2. **Red check.** Before any code is written, each unit's acceptance commands run against the base tree in a throwaway worktree. For a unit that adds or fixes behavior, at least one command must fail there; if they all already pass, they prove nothing, and the plan goes back for stronger checks. Units marked `mechanical` (renames, refactors) are exempt, since their tests should stay green.

   **Restoring the base between commands.** The red check and the acceptance run on the PR head both start every command, and end, from the base captured before the first command: the HEAD commit, the real `.git` and submodule git directories, their config and `info/attributes`, each submodule's `.git` file and the pinned shared skills commit. A command can deinitialize the shared skills submodule or check out an older commit; restoration puts HEAD back at the captured commit, resets and cleans the tree (untracked nested repositories included, `git clean -ffdx`), re-initializes submodules from their cached objects only (`git submodule update --init --no-fetch --checkout --force`), cleans each submodule, and checks that HEAD and the shared skills pin are the captured ones. It never fetches: every transport, https and file included, is refused, with no credential helper, askpass or token. Anything that fails (missing cached objects, a git stage, a changed pin) raises an error that stops the run; it never counts as a command's result, no later command runs, and an acceptance run that stops this way hands the PR to Kenny without a merge.

   Commands may write the clone's `.git`, so restoration treats command-written `.git` state as untrusted. It does not restore all of `.git`; it enforces these things. First, before it changes anything, a preflight refuses (fails closed): a clone folder, `.git` or submodule git directory that is no longer the directory captured at the start (removed, or replaced by a symlink or gitfile, itself or a folder above it), a submodule `.git` file that no longer matches the captured pointer into `.git/modules`, a submodule path that became a symlink, a non-empty `filter.*.smudge`, `clean` or `process` setting, and a `core.worktree` in the clone's config or one in a submodule's config other than its captured work tree. The effective config is read, includes followed. A submodule worktree and `.git` file removed by `git submodule deinit` are fine as long as its cached git directory is intact. Second, every restoration and check git call, and the writes that put control files back, run under the same `sandbox-exec` profile as the commands with the same minimal environment. That profile denies network, the home folder (except toolchain caches) and the Keychain, and allows writes next to the clone and in the system temp folders (`/private/tmp`, `/private/var/folders`), exactly as for the commands: a program that state planted after the preflight still manages to name, for example through a process a command left running, gets those permissions and no more. Third, git runs with hooks and fsmonitor off (`core.hooksPath=/dev/null`, `core.fsmonitor=false`), no home-folder attributes or excludes file, no system or global config and no transport (`GIT_ALLOW_PROTOCOL` empty as well), as top-level options and environment that git passes on to submodule children, and every call is pinned with `--git-dir`/`--work-tree` to the captured directories. Fourth, after the preflight the control files that can name a program or move the repository (`config`, `config.worktree`, `commondir`, `gitdir`, `info/attributes`, in `.git` and each submodule git directory) are put back to their captured bytes or removed. Ordinary commands change some of them (`git submodule deinit` rewrites `.git/config`), so a change there is not refused by itself. Without `sandbox-exec` (or inside another sandbox) restoration fails closed. A process a command leaves running can still change the clone after restoration, as it could before. Restoration does not check the contents of the object store: a command can still corrupt objects, and the next command then sees broken files, not a program run by iwb.
3. **Plan approver.** The other agent's review bot approves: `codex-pr-gh` approves plans from `claude-dev-gh`, and `claude-pr-gh` approves plans from `codex-dev-gh`. It runs that family's strongest model read-only on the issue, the repository, the plan and the gate results, and judges whether the plan solves the issue as written, whether each unit is minimal and inside its scope, whether the acceptance commands would catch a wrong implementation, and whether tiers and risks are honest. Its verdict is one of:
   - **approve**;
   - **revise**, with specific changes, sent back to analysis once and then reviewed again. This budget is apart from the one for gate and `lint-plan` send-backs, which also allow one revision, so a lint failure never uses up the reviewer's revision;
   - **reject**, which marks the issue `bot:blocked` with the reasons.

   The approver may raise a unit's tier or risk and may add acceptance commands. It can never lower a tier or remove a check. Tier 2 plans get the approver at high effort, and every non-mechanical Tier 2 unit must pass the red check.

On approval, the approver records it the way the orchestrator already expects: `review-plan approve operator codex-pr-gh session iwb.<owner>.<repo>.<n> create-run ...` writes a review record, and the worker then runs `create-run ... yes review-id <id>`. The record is bound to the plan hash, expires, and is consumed by one run, so a revised plan needs a new approval. The approver posts its verdict and reasons on the issue as its review bot and adds `bot:approved`.

Why this is safe without a person in the loop:

- The bots never push to a default branch except via a gated squash merge of a reviewed bot PR (step 6). `drive` does merge units, but only locally, into the `bot/` branch of `iwb`'s own clone; the orchestrator pushes nothing. Work reaches GitHub only as a draft PR on a `bot/` branch, pushed by `iwb` as the worker bot.
- Every PR gets a second cross-family review, of the code this time.
- Nothing reaches a default branch unless the gate in step 6 passes: a clean cross-review of the exact head commit, the acceptance commands passing on a fresh clone of it, no protected path, no failing check. Everything else waits for Kenny.
- Kenny can stop anything at any time: `bot:stop` on an issue or PR stops it at the next pass, and `"paused": true` in `config.json` stops every worker.

### 5. Coding

Coding (`iwb code`, step 4b) picks up a plan that step 4a approved, as long as the plan file is still the one that was approved. It runs only in repositories listed in `coding_repos` in `config.json`; the pilot is `kennylhilljr/ecc-customization`. Elsewhere an approved plan waits, with a one-line note on the issue. The scheduled job runs it only when `"coding_live": true` is set, separately from step 4a's `approval_live`.

The worker labels the issue `bot:in-progress` and starts an orchestrator run with the approved plan:

- **Where.** A fresh clone of the target repository that `iwb` owns, under `~/.local/state/issue-worker-bots/repos/`, never one of Kenny's checkouts. The branch `bot/<issue-number>-<slug>-<attempt>` is created at the default branch's tip and is the run's target branch. `<attempt>` is a short hash of the run id (`iwb.<owner>.<repo>.<n>.<UTC time>`), so a retry never collides with an earlier run or branch. The orchestrator's state and worktrees live under the same directory, so these runs never contend with Kenny's own orchestrator runs.
- **Approval record.** The approval is recorded the way the orchestrator expects, with the approving review bot as operator: `ecc review-plan --json --approve --operator <review bot> --session iwb.<owner>.<repo>.<n> -- create-run --run-id <id> --plan <file> <config flags>`, then `ecc create-run ... --yes --review-id <id>`. The record is bound to the hash of that exact command plan, expires after an hour and is used once. `drive` is gated the same way and gets its own record right before it runs.
- **Shared skills submodule** (skills-catalog M3: SUB-4, SUB-6, SUB-7, SUB-8, SUB-13). Every clone `iwb` makes of a repository (the analysis and scan clone, this work clone and the fresh clone of a PR head for the acceptance run) passes `--recurse-submodules --shallow-submodules` with `-c protocol.file.allow=never -c protocol.ext.allow=never -c protocol.allow=never -c protocol.https.allow=always`, so a submodule can be fetched over https only. Right after the clone the harness, never an agent, runs the submodule check: with no `.agents/skills/shared` entry in `.gitmodules` it passes with nothing to record; an entry whose URL is not exactly `https://github.com/kennylhilljr/skills-catalog.git` stops the run with `submodule URL not allowed`; a missing `.agents/skills/shared/catalog.json`, or a `-` or `+` prefix from `git submodule status`, stops it with `shared skills missing`. The run stops as on a clone failure, with the reason in the run log and on the issue: an analysis, approval or coding run labels the issue `bot:blocked` with the reason (a retry on the same default branch would fail the same way; removing the label starts again at once), and the acceptance clone of a PR head hands the PR to Kenny. A scan only logs it. The run log records `shared skills: <commit>` or `shared skills: none`. The clone runs with the bot's read token in the git environment. prbot's `git_env` clears every credential helper and sets one only for `https://github.com`, so the token is never offered to any other host, even by a repointed submodule URL. The clone also runs with `-c core.askPass=` and without `GIT_ASKPASS` or `SSH_ASKPASS`, so a host that asks for a login gets none. Only a clone whose error names a submodule and that checked out the repository itself completely (HEAD resolves, `.gitmodules` exists, no tracked file differs) counts as a failed submodule fetch; any other failure is a clone failure. Recursion fetches the submodule before the URL check runs, as DESIGN 4.2 of the catalog specifies; the clones that recurse are of the default branch, or of a PR head that the merge gate already found free of protected-path changes, so `.gitmodules` there is content Kenny merged. If the submodule fetch fails with the token (GitHub refusing it for a repository outside the installation), `iwb` checks the URL and retries once with `git -c credential.helper= submodule update --init --depth 1` in an environment without the token and without system or global git config, then runs the check; the log says which path worked. A second failure stops the run. The repair round's fetch of the PR branch into this clone stays without recursion: HEAD stays on the default branch, whose submodule the clone already fetched and checked, and a PR head whose `.gitmodules` or `.agents/skills/shared` differs from the default branch stops the round. The trusted copy made after the run (see "Check and commit") keeps `--no-recurse-submodules`: the result branch carries only the gitlink.
- **Merge approval.** If the repository has no `.orchestration/team.json`, `iwb` writes one with `"merge_approval": "agents"` into its clone, kept out of git. Without it the orchestrator would wait for a person to approve each merge into the `bot/` branch; the plan approver already stands in for that, and the PR itself still goes through step 6's merge gate. The same file turns off the architect's milestone-start plan check (`roles.architect.when` without `milestone_start`): the plan approver already red-checked the plan, and an architect that could not answer stopped the drive with `no_architect`. It also names the milestone for the product owners who accept the run at milestone end: the goal is the issue and the exit criteria are the units' acceptance commands, written to `.orchestration/milestone.md` (also kept out of git) and run again on the result as the milestone gates. With no milestone they saw `(none configured)` and rejected every run. It also turns off the orchestrator's practices pass (`"learning": {"enabled": false}`): the delivery lead would merge lessons into `AGENTS.md`, `CLAUDE.md`, `.agents/skills/**` and `.agents/LESSONS.md` on the `bot/` branch, outside every plan's scope, and the scope check after the run refused it (openclaw-ecc-orchestrator#27). A repository's own `team.json` is used as it is, except that `iwb` turns the practices pass off in its clone too (marked skip-worktree, so it stays out of git).
- **Runners.** The run gets an orchestrator config with the runner certifications and model catalog (`ecc_config` in `config.json` overrides them). Without certifications no runner can be assigned, so before labeling anything `iwb` reads them the way the orchestrator does and checks that `claude` and `codex` (`ecc_runners` in `config.json`) are certified and that no certified runner expires within the 6-hour run timeout. Certifications expire weekly; a run started just before would lose runners half way. If they fall short, the issue is skipped with a log line and tried again an hour later, with no label or comment.
- **Orchestrator version.** `iwb` runs the orchestrator checkout next to it, or `ecc_path` in `config.json` (for example a worktree kept at `origin/main`). Before a run it fetches that checkout. When the checkout is on branch `main`, has no changes to tracked files and is strictly behind `origin/main`, it fast-forwards it (`git merge --ff-only`, hooks off) and logs it, so a merge to the orchestrator's main does not stall coding until someone pulls. Otherwise it skips the issue, the same quiet way, unless `HEAD` is `origin/main`. It never resets, stashes or switches branches there; Kenny's working checkout is often on a feature branch or has work in progress.
- **Run.** The orchestrator routes each unit to the model for its tier, runs it in a worktree, runs the acceptance commands, escalates one tier on a real failure, and fast-forwards the `bot/` branch as units pass. The bots never call `ecc merge`, and nothing in the orchestrator pushes.
- **Check and commit.** After the run `iwb` treats its clone, including everything under `.git` (hooks, config, includes), as the agents' work and never runs git there with a token. It creates a new bare repository and fetches the `bot/` branch into it with no token in the environment; git there reads no system or global config, runs no hooks, and refuses a branch that doesn't start at the default branch tip cloned before the run. In that copy `iwb` compares the result with the default branch. Any changed file outside the plan's scope or on a protected path blocks the issue, and nothing is pushed. A rename counts as both its old and its new path. Otherwise the result becomes one commit authored and committed by the worker bot (prbot's identity), and only then is a contents-write token requested, for a push to `https://github.com/<owner>/<repo>.git` (never a remote name) and the `bot/` branch only. A push to any other branch or repository is refused in code. The copy is deleted afterwards.

Before `create-run`, an approved plan with a unit cost limit of 0 or none blocks the issue with that reason instead of starting a run that would stop at once with `needs_owner`. The plan file is not changed, since the approval digest covers it; removing `bot:blocked` replans the issue.

A run that stops (`drive` exits non-zero: budget, no progress, needs an owner) blocks the issue with the orchestrator's reason, cut to 200 characters with anything shaped like a token removed. Each run is its own process holding its issue's lock (README "Parallel runs"). A run whose process died leaves `bot:in-progress` behind with the lock free, and the next pass blocks the issue as interrupted rather than starting again.

`drive` runs in its own process group. Every 30 seconds `iwb` checks `"paused"` in `config.json` and reads the issue's labels for `bot:stop`. On either, it stops the whole group (SIGTERM, then SIGKILL after 30 seconds; `kill_group` treats the group as gone once its leader has exited and `killpg` reports ESRCH, or EPERM, which macOS returns when only zombies are left in the group), posts one short comment as the worker bot, and leaves the issue as it was: no `bot:blocked`, nothing pushed. Coding starts again from the approved plan once the stop is undone. Reaching the 6-hour timeout stops the group the same way but blocks the issue.

When `drive` fails and an attempt log under the run's orchestrator logs shows the runner CLI out of credits ("You've hit your usage limit" and similar), the plan is not at fault: the orchestrator only saw `runner_exit_1` and stopped with `needs_owner`. `iwb` then does not block. It puts `bot:approved` back with a short comment, and no plan authored by that runner starts coding until the reset time the runner named (at least 1 hour, at most 7 days; 1 hour when it names none). Plans for the other runner keep going. That wait applies without `"runner_fallback"`; with `"runner_fallback": true` such a plan is coded by the other runner instead (when that runner is not limited too), whatever the family of the plan's approver (decided 2026-11-12): the PR is labeled `agent:<runner>` with the runner that wrote the code, so its cross-review and the merge gate come from the other family than the code's author, the merge waits for that review (through that family's usage limit if need be), and the repair round is written by the code's author.

The pushed branch is saved in `state.json` as soon as the push succeeds, and the PR URL as soon as the PR exists. If `gh pr create` or `gh pr ready` fails, the next try an hour later continues from that branch and PR without running or pushing again. When a later attempt opens its PR, the PRs of earlier attempts on the issue are closed with a link to the new one.

### 6. Pull request and review

When the commit is pushed, the worker opens a draft PR with `Closes #<n>`, the label `agent:claude` or `agent:codex`, and the plan's units. It marks the PR ready, labels the issue `bot:pr-open`, and the `pr-review-bots` watcher sends the PR to the other agent for review within 5 minutes.

If the review raises P0, P1 or P2 findings, the worker runs one repair round. Each finding becomes a unit with the finding as its instructions and a test for the failing case it describes as part of the work (the plan's acceptance commands must still pass), at the same tier as the plan units it names, which is exactly the clear kind of work a cheap model can do. The round starts from the PR head and is pushed as one more commit by the worker bot to the same `bot/` branch; `prbot` reviews the new head. After that round, if findings remain, or if anything else fails, the issue gets `bot:needs-kenny` with a one-paragraph reason and the PR waits for Kenny.

Merging (decided 2026-11-11, behind `"auto_merge": true` in `config.json`, off by default): a worker's PR is squash-merged by `iwb`, as the worker bot and only while its head is the reviewed commit, when all of these hold: it is the worker bot's own non-draft PR from a `bot/` branch and GitHub can merge it cleanly; the latest cross-review by the review bot of the other family than the runner that wrote the code (the other agent's, unless `runner_fallback` switched runners) reviewed the head commit and has no P0, P1 or P2 findings (P3 findings pass and are listed in the merge comment); the plan's acceptance commands and the repository's `test_commands` pass on a fresh clone of the head (none determinable means no merge); no changed file is a protected path; and no check run or commit status on the head is failing or pending. The merge uses the API's `sha` check (the same as `gh pr merge --match-head-commit`), so a push after the review can't slip in. After the merge the issue gets a comment and `bot:done`. At most one merge per pass, and a repair round counts as the pass's coding run.

## Coming back to an issue

The bots look at every open issue they picked up on each 5-minute pass; there are no webhooks for now. A review bot's verdict on a plan also goes into the next analysis, so a revise verdict reaches the planner. Once coding has started (`bot:in-progress` or `bot:pr-open`), comments on the issue no longer start a new analysis: feedback belongs on the PR from then on. A `replan` command, or a revise verdict, is acknowledged only when the new analysis is posted: a held pass, a model failure, an unusable answer or a failed post leaves the request pending for the next pass. These are the things that bring a bot back:

When a trusted comment asks for `status` or tells the bot to `proceed`, the reply names the real state of the issue (which gate is closed, whether coding is running or stopped, whether a PR is open or merged) and runs no model. Issues with `bot:blocked` or `bot:stop`, and every issue while iwb is paused, do not answer commands: the blocked comment explains a block, and removing `bot:blocked` restarts from analysis.

| Trigger | How it's detected | What the bot does |
| --- | --- | --- |
| A trusted comment after any bot answer (questions, no-code, plan, approval, blocked) | Comments from Kenny or a trusted opener newer than the bot's last post; a trusted bot account (login ending in `[bot]`) counts only with a command | Analysis again, with the comment as input; on a plan, a revised plan that goes through approval again |
| The issue's title or body is edited | A hash of title and body saved at the last analysis | Analysis again |
| `agent:claude` or `agent:codex` changed after pick-up | The label against the worker on record | Hand over: the new worker analyzes from scratch, the old one posts a one-line hand-off |
| The issue is reopened | Open again after being recorded as closed | Back to analysis unless a bot PR is still open |
| `bot:blocked` removed by Kenny | Label gone | Retry from analysis |
| `bot:stop` added | Label | Stop at once: cancel any run, comment, take no further action until it is removed |
| A trusted comment that mentions the worker bot | `@claude-dev-gh` or `@codex-dev-gh` plus a command: `replan`, `stop`, `switch codex`, `status` | Runs the command |
| P0-P2 findings on the worker's PR | The cross-review bot's latest review of the head commit | One repair round (step 6); after it, `bot:needs-kenny` |
| A clean review of the worker's PR head | The cross-review bot's latest review, P3 findings allowed | Gated squash merge (step 6), or `bot:needs-kenny` with the reason |
| CI failing on the worker's PR | Check runs on the PR head | One fix round, with the failing log as the instructions |
| The worker's PR closed without merging | PR state | Comment on the issue, `bot:blocked`, OpenClaw attention |
| The worker's PR merged (by `iwb` or Kenny) | PR state | Comment, `bot:done`, nothing further |
| No reply to questions | 7 days after the questions | One reminder; after 14 days `bot:stale`, and the bot stops |

What never brings a bot back: comments from accounts that are not trusted, the bots' own comments, other bots' comments except reviews on the worker's PR, a trusted bot account's comments other than commands, and reactions. However it is triggered, an issue gets at most `analysis_cap_per_issue` (default 6) analyses in 24 hours (see "Budgets and limits"), so a bot answering the worker can't run analyses without end.

## Model choice

Expensive models where judgment matters, cheaper models where the instructions are clear, and escalation instead of starting big.

| Step | Claude worker | Codex worker | Why |
| --- | --- | --- | --- |
| Analysis and planning | `opus` (Opus 5.5), high effort | `gpt-6-astra`, high effort | Reading an unfamiliar codebase and splitting work well is where mistakes are costliest |
| Tier 0 coding: mechanical, small, fully specified | `haiku` (Haiku 5.5) | `gpt-5.6-terra`, low effort | Renames, fixture updates, one-function fixes with a failing test to satisfy |
| Tier 1 coding: normal, clear plan | `sonnet` (Sonnet 5.5) | `gpt-5.6-sol`, medium effort | Most units after a good plan; the older workhorse is enough when the plan is specific |
| Tier 2 coding: risky or hard | `opus` (Opus 5.5) | `gpt-6-astra` | Security, data and architecture work, or after cheaper tiers failed |
| Plan approval and agentic clarification | `opus` (Opus 5.5), approving Codex's plans | `gpt-6-astra`, approving Claude's plans | Judging a plan is judgment work, and a different model family catches different mistakes |
| Repair after review | Same tier as the original unit | Same | Findings are specific instructions, so the cheap tier usually suffices |
| Issue comments and status notes | `haiku` | `gpt-6-luna` | Short summaries |

These go in the orchestrator policy (`cli_models`), not in the orchestrator's code, so swapping a model is a config change. `iwb` writes that policy for each run (`CLI_MODELS` and `orchestrator_policy` in `iwb`) unless the repository has its own `.orchestration/config.yaml`. The worker's CLI authors, both CLIs may review, and `review_independence` is `persona`, since the orchestrator lets Claude serve Tier 0 only then. The API runners are left out: dispatch launches coding CLIs only, and the drive environment carries no API keys. The Codex list comes from the models the CLI reports today. On the Claude side, "older and cheaper" is better served by the smaller classes (Sonnet, Haiku) than by older Opus versions; I have no pricing data showing older Claude versions cost less on a subscription.

Two cautions:

- **Subscription quota is the real budget.** Analysis and approval on the frontier models spend quota fastest, so each runs once per version of a plan, and re-analysis only happens on the triggers listed under "Coming back to an issue".
- **Measure before trusting the table.** The tiers above are a starting point. After the first 20 or so issues, compare escalation rates per tier: a tier that escalates most of the time should start one tier higher, and one that never escalates might drop a tier.

## Stalls, retries and events

Waiting without noise was the gap: a PR that waits only logged a line. `iwb` now records `wait_since` in the issue's state entry on the first wait of a pass and removes it on any other outcome. Past 2 hours without a review of the head, or 6 hours for running checks or an unknown mergeability, it sends one attention alert guarded by `alerted_at`. Entries whose `analysis_failed_at` or `work_failed_at` is older than 3 hours with nothing since (no newer analysis, the plan still waiting to be coded) raise one alert too. Alerts add no step, no label and no API call, and a failure to send one never reaches the pass. State files without these fields behave as before.

Retries back off. `fail_count` counts the failed tries of an entry in a row, including the analysis and coding failures that never touched `attempts`. The wait before the next try is `min(RETRY_AFTER * 2^n, 6 hours)` with n the failures before the latest one, so an hour, two, four, then six. One exception makes retries faster, never slower: a first failure that looks transient waits ten minutes. The fifth failure sends one attention alert, guarded by `alerted_at`. Any success clears the count. The stall alert for a failed try that nothing retried waits for the backoff delay plus an hour when that is longer than 3 hours.

Events: `record_event` appends one line per transition to `events.jsonl` in `WORK_DIR` (`ts`, `key`, `step`, `outcome`, `duration_s`, `runner`, `cost_usd`, `attempt`). The duration of an event runs from the previous event of the same issue (kept as `last_event_at` in its state entry), and from `picked_up_at` for the first one, so summing durations gives issue-to-merge time and the gaps between steps show idle time. Cost is null until a runner reports it. The write is one `O_APPEND` write and any error is swallowed after one log line.

Red at the base. The red check already runs at approval. The approval entry now keeps its result (`approval.red`: per unit whether it is mechanical, per command whether it failed on the unchanged code), and `merge_now` requires one such command per non-mechanical unit to pass on the head. The requirement applies only to an approval that holds this evidence, so entries approved before the change, approvals by rule, and mechanical or documentation units behave as before; `require_red_at_merge: false` removes it. The analysis prompt asks for `criteria` with `covered_by_unit`, checked only when the issue body has unchecked checkboxes (`require_criteria: false` removes that check). The static half (the plan lint's vacuous-acceptance finding) lives in the orchestrator.

Scope at the gate. `pr_gate` runs `scope_problems` over the PR's changed files (old paths of renames included, from the files read already) against the approved plan's unit scopes and the repair units' scopes. Publish checked the same rule when the run finished; the gate checks it again because the branch can move after the push. A violation hands the PR to Kenny, like a protected path.

Alerts are not lost. `attention()` hands the alert to `prbot.openclaw_attention`; a `False` result (or an exception) appends the event to `attention-fallback.jsonl`, so a closed OpenClaw gateway leaves a record. A queue file moved to the rejected folder calls `attention()` once with the reason, since launchd stops seeing it once it leaves the queue. Exceptions that a pass catches broadly now keep their traceback in a per-run file under the state directory's `logs/` (secrets removed, mode 0600); the log line keeps the short message and the path.

Intake trust is visible. Intake already refused issues from accounts that are not the owner or in `trusted_openers`; it now says so. `qualifies` counts each refusal under the login at fault, `cmd_intake` logs the per-pass counts, and the first refusal of a bot-shaped login sends one alert (persisted in `_untrusted_alerted`). A pass loads the trusted set once and passes it down. `label_added_by` keeps its answer per `repo#n:label` in `_label_actor`, keyed by the issue's `updated_at`, which GitHub moves when a label changes; entries are used only for issues unchanged for at least two minutes and are dropped after 30 days unused. A cache hit saves the paginated events request, and any change to the issue misses.

## Budgets and limits

| Limit | Default | On reaching it |
| --- | --- | --- |
| Coding and repair runs at once | 4 (`code_concurrency`), at most 3 per runner (`max_parallel`), one per repository | Approved plans wait for a free slot |
| Analyses per pass | 3, run at the same time (`analysis_concurrency`) | The next issue waits for the next pass and keeps why it needs one (a requested replan, a revise verdict, a reopen) until an analysis is posted |
| Analysis attempts per issue | 2 | Questions posted on the issue |
| Analyses per issue in 24 hours | 6 (`analysis_cap_per_issue`); model failures are not counted | `bot:needs-kenny` with one comment and an OpenClaw attention event; removing the label resets the count and analyzes again |
| Analyses across all issues in 24 hours | none (`analysis_daily_limit`) | The issue waits for a later pass |
| Cost per issue | `drive --max-cost-usd`, from `max_cost_usd_per_issue` in `config.json` (default $5) | Run stops, issue labeled `bot:blocked` with the reason |
| Cost per unit | `budget.maximum_cost_usd` in the plan, above 0; the planner is told to use `max_cost_usd_per_issue` unless the unit is clearly smaller | Unit stops with `budget_exhausted`; a plan with 0 is sent back before review, or blocked before `create-run` if already approved |
| Time per issue | `drive --max-hours` from the units' minutes (checked between steps); each coding attempt capped at 1 hour (`runner_timeout`, overridable in `ecc_config`); 6 hours hard timeout | Run stops, issue labeled `bot:blocked` with the reason |
| Repair rounds after review | 1 | PR waits for Kenny |
| Units per plan | 8 | Analysis is asked to split the issue into smaller issues |

## Status labels

`bot:queued`, `bot:no-code`, `bot:needs-info`, `bot:planned`, `bot:approved`, `bot:in-progress`, `bot:pr-open`, `bot:needs-kenny`, `bot:done`, `bot:blocked`, `bot:stale`, and `bot:stop` (set by Kenny). `bot:proposed` is not a status: it marks an issue `iwb scan` filed, and stays. Each change also posts a one-line comment from the worker bot, so the issue timeline tells the story.

## Safety

- Only issues opened or labeled by Kenny are worked on.
- Analysis runs read-only. The analysis, approval and scan models run inside a clone of the target repository, whose files a bot PR may have changed, so they load no settings or hooks from it: Claude Code runs with `--setting-sources user` (a `.claude/settings.json` hook in the clone would otherwise run with the CLI's environment) and Codex with `--disable hooks`. Claude Code also runs with `--tools "Read,Grep,Glob,Agent"`, so only those built-in tools exist for it and its subagents. Without it, `EnterWorktree` created a worktree and branch in the clone and `Skill` ran, since `--allowedTools` only auto-approves tools and does not remove the rest. It also runs with `--settings '{"disableAllHooks": true}'`, so user and plugin hooks do not run in the clone either: `--setting-sources user` still loaded the user's plugins, and one plugin's session hook wrote files into the clone on every run. `EnterWorktree`, `ExitWorktree`, `Skill` and `Workflow` are also on the deny list as a fallback. Checked on 2026-12-17 against claude 2.1.345 with a scratch clone: the parent and a subagent each listed only Agent, Glob, Grep and Read, and the clone's worktrees, refs and status (ignored files included) were unchanged (issue #116). They get the scrubbed environment described below (`drive_env`), not `iwb`'s own. Coding runs only in repositories listed in `coding_repos`, inside orchestrator worktrees of `iwb`'s own clone, never on `main` or a checkout Kenny uses. Before anything is pushed, the run's actual changes are checked against the plan's scope and the protected paths.
- Analysis, approval and scan runs may use subagents, so independent reads and checks fan out in parallel: Claude Code gets `Agent` added to its allowed tools, and Codex runs with `--enable multi_agent_v2`. The prompts say the model may delegate and must merge its subagents' findings into its one answer in the usual format. A subagent gains nothing its parent lacks. Claude Code subagents share the run's permission context: `dontAsk`, the same allowed and denied tools, and `--setting-sources user`. A subagent type whose definition asks for Bash, Write or Edit gets only `Read Grep Glob`, and the clone's own `.claude/agents` are not loaded. Codex subagents run under the same `-s read-only` sandbox, and an untrusted clone's `.codex/config.toml` is ignored. `multi_agent_v2` loads the parent's thread from Codex's thread store to start a subagent. `--ephemeral` keeps the thread out of every store, so every spawn failed under it ("no rollout found for thread", "no thread with id"). Codex now runs with `-c experimental_thread_store={type="in_memory", id="iwb"}` in place of `--ephemeral`. Subagents start, and the run still writes nothing to `CODEX_HOME`: no session file, no thread rows in its SQLite stores and no history line. `-c` rejects unknown keys, so a Codex without this setting fails the run instead of saving it. Subagents run inside the CLI's own process group, so the 30-minute `MODEL_TIMEOUT` kills them with it. These runs have no dollar cap, before or after this change. Checked on 2026-12-17 against claude 2.1.345 and codex-cli 0.178.0 with a scratch clone that planted a write-capable agent, hooks, an MCP server and a full-access Codex config: no subagent ran a command or changed a file (issue #115).
- Analysis, approval and scan Codex runs (`run_model`) get none of the user's tools that run outside the `-s read-only` sandbox. The user's MCP servers and plugins come from `$CODEX_HOME/config.toml`, and web search and the account's Codex apps are on by default. MCP servers and apps run outside the sandbox, so a model could use them to write or reach the network. `--ignore-user-config` skips `config.toml` (its MCP servers, plugins and other settings) while the login is still read from `CODEX_HOME`; `-c web_search="disabled"`, `--disable apps` and `--disable plugins` turn off what stays on by default. The model and effort are passed on the command line, so the user's defaults are not needed. Codex rejects an unknown flag, `-c` key or feature, so a CLI without these controls fails the run instead of running without them. A system or managed Codex configuration layer (such as `/etc/codex/config.toml`) is still loaded, and `-c mcp_servers={}` would not help: `-c` merges into the table rather than replacing it (checked with `codex mcp list`). So `run_model` refuses a read-only Codex run that such a layer would give an MCP server (issue #127). `codex mcp list` takes no `--ignore-user-config`, so `codex_mcp_servers` runs `codex mcp list --json --disable apps --disable plugins` in the clone, through `run_cli` so a timeout kills Codex's process group, with `CODEX_HOME` set to a new directory that holds only symlinks to the user's `auth.json` and `auth.lock` (dangling until Codex creates the lock). That leaves every layer but the user's, including cloud-managed config, which needs the login; Codex writes a refreshed token through the symlink to its target, and the shared lock keeps that serialized with other runs. Removing the directory removes only the links. `codex login status` must pass in that directory first: a login the probe can't see (no `auth.json`, or one kept only in the keyring, whose key is derived from the home path) would hide cloud-managed config, so it refuses the run too. Any server, enabled or not, a non-zero exit or output that is not a JSON list raises `CodexConfigError` before `codex exec` starts. Analysis and approval stop with `bot:blocked`, the reason on the issue and an OpenClaw notice, like a failed shared skills check, since a retry would fail the same way; a scan has no issue, so it records `failed_at` and sends one notice until a scan runs again. The host running `iwb` has no such layer. The Claude side already runs with `--strict-mcp-config` and no MCP config, and disallows the web tools (issue #117).
- Workers never push to the default branch except via a gated squash merge of a reviewed bot PR (step 6), and never change repository settings, secrets or workflows. Changes to `.github/workflows`, secrets, credentials and deploy configuration are refused by the policy gate; no agent can approve them.
- Tokens come from `prbot`: one hour, one repository, never printed or saved.
- The orchestrator and the runner CLIs get a scrubbed environment: the base names the orchestrator's runners use (`PATH`, `HOME`, `USER`, `LOGNAME`, `LANG`, `TMPDIR`, `TERM`, uv's cache settings) plus `CLAUDE_CONFIG_DIR`, `CODEX_HOME` and the XDG folders, which the CLIs use to find their own logins. No `GH_TOKEN`, `GITHUB_TOKEN`, `PRBOT_*` or other tokens; `drive_env` in `config.json` can add a name, never one of those. When `PATH` holds more than one copy of `claude` or `codex`, `iwb` runs each copy's `--version` to put the newest first; those probes get the same scrubbed environment, so this holds during analysis, approval, scan and coding preparation as well. The run pushes nothing, so it needs no GitHub credentials.
- `drive` does not run under `sandbox-exec`. It was tried on 2026-10-30 with a profile that allowed writes only to the issue's checkout, the orchestrator's state and worktrees, the CLIs' config and cache folders, and temp. Claude Code worked under it. Codex did not: its own `workspace-write` sandbox rejected every write, even inside the allowed checkout, and the same command with the same scrubbed environment worked without the outer profile. The orchestrator routes units to both CLIs, so the outer sandbox would break Codex units. Writes are limited instead by each CLI's own sandbox (Codex `workspace-write`, Claude Code `acceptEdits` with an allowlist of edit tools) and by the scope check before anything is pushed.
- `state.json` is written atomically (a temporary file in the same folder, then a rename), under a lock (`state.lock` next to it) that every pass holds from reading the file to the rename. Each pass re-reads it just before saving and writes back only the fields it changed in each issue's entry, so a long coding run never overwrites what another pass recorded meanwhile, even on the same issue. A state file that isn't a JSON object, read again while holding `state.lock` so a good file another pass just wrote is never mistaken for it, is moved aside to `state.json.corrupt-<UTC time>` and the pass starts empty; the hidden pick-up markers keep intake from repeating work. Saved plans are written the same atomic way.
- The push after a run happens from a new repository `iwb` makes, never from the clone the agents worked in (see "Check and commit" above).
- The guard hook and the `cross-review` skill already stop agents from posting or pushing as Kenny.
- In this checkout, a Claude Code hook (`.claude/hooks/check_tool.py`) refuses secret-file edits and commands that run the live pipeline, `install-intake.sh` or launchctl changes, and runs the suite after edits to `iwb` or `tests/`. File and program names compare case-insensitively, like the APFS volume the checkout is on, and program names built by globs, braces or variables are refused when they can name a guarded program. Before an `iwb` subcommand, a glob in a path (with a slash) that cannot match `iwb` is allowed; variables, command substitution and shell syntax the hook does not model (zsh extended globs, `=` expansion, extglob, tilde) are still refused. It catches mistakes; it is not a sandbox.

## Bridge to OpenClaw

Goal: what the bots do on GitHub shows up in OpenClaw, Kenny can answer from either side, and nothing about OpenClaw gets exposed to the internet unless that is chosen on purpose.

### What OpenClaw accepts today

| Piece | Where | Rule that matters here |
| --- | --- | --- |
| Event log | `~/.local/state/openclaw-ecc-orchestrator/openclaw-events.jsonl` | One JSON event per line. `seq` must rise across every writer, so writers go through the runtime's `JsonlEventSink`, which takes a file lock, redacts secrets and truncates long text. |
| Event types | `docs/openclaw-events.md` | The plugin renders seven known types and ignores any other type. Every event needs a `run_id` matching `^[A-Za-z0-9][A-Za-z0-9._-]{0,95}$`. |
| Decision inbox | `~/.local/state/openclaw-ecc-orchestrator/decisions/` | One decision per file, written to a temp name and renamed in. A decision only counts if its binding fields (request id, run, unit, action, plan hash, session) match a pending `approval.requested`. Replays are rejected. |
| Gateway | `http://127.0.0.1:18789/` | Local only. GitHub cannot reach it. |

One detail drives the event choice below: the plugin creates a run entry for every `run_id` it sees, including on `attention.required`. Emitting one event per GitHub issue under its own `run_id` would fill OpenClaw's run list with one fake run per issue.

### Phase A: polling bridge (no exposure)

The bots already look at GitHub every 5 minutes. They also emit what they did into the event log.

- **Writer.** `iwb` and `prbot` import `JsonlEventSink` from the installed runtime (`~/.local/share/openclaw-ecc-orchestrator/runtime/src`) and call `emit(type, run_id, unit_id, data)`. The `reason` starts with a tag naming the bot it is about (`[claude-dev-gh]`, `[codex-dev-gh]`, `[claude-pr-gh]`, `[codex-pr-gh]`, or `[iwb]`/`[prbot]` when no single bot applies), because Slack shows every bot under one identity. Locking, ordering, redaction and truncation come with it. If the runtime can't be imported or the file is locked for too long, the bot logs it once and carries on; GitHub work never waits on OpenClaw.
- **One pseudo-run.** All GitHub activity uses a single `run_id`, `github`, so OpenClaw shows one entry for it instead of one per issue.
- **Only what needs Kenny, as `attention.required`.** This type renders today with no plugin change:

| Bot moment | `reason` (100 characters max after the tag) | `detail` |
| --- | --- | --- |
| Questions posted | `[<worker login>] questions: <repo>#<n>` | issue title, URL, worker bot, model |
| Plan posted | `[<worker login>] plan ready: <repo>#<n>` | title, URL, number of units, highest tier |
| Issue blocked | `[<worker login>] blocked: <repo>#<n>`, `[<worker login>] needs-kenny: <repo>#<n>` | the reason, URL |
| Review with P1 or P2 findings | `[<reviewer login>] review findings: <repo>#<pr>` | reviewer bot, number of findings, URL |

- **Everything else, as `github.activity`, later.** Picked up, no-code answers, PRs opened, reviews without findings, pushes. The runtime's `make_event` rejects types it doesn't know, so this needs two small changes first: `github.activity` added to `EVENT_TYPES` in the orchestrator runtime (required field `kind`, no unit), and a plugin case that keeps a bounded list (like `merges`) and never creates a run. Until then, only the four moments above are emitted.
- **Once per moment.** Each emitted event is recorded in the bot's state file (for example `events: ["plan ready"]` on the issue entry), so a pass never emits the same moment twice.

All text from GitHub stays display data. The plugin already sanitizes it, and nothing in OpenClaw acts on its content.

### Phase B: webhooks (optional, seconds instead of minutes)

Only worth it if 5 minutes is too slow.

- **Which App.** `openclaw-ops-assist`, if Kenny controls its settings and it should be OpenClaw's GitHub identity; otherwise a new read-only App, `openclaw-gh-events`, subscribed to issues, issue comments, pull requests and pull request reviews. The worker and review bots keep webhooks off.
- **Receiver.** A small standard-library HTTP server on `127.0.0.1`, published through Tailscale Funnel (already on Kenny's tailnet) or a Cloudflare Tunnel. Before anything else it checks `X-Hub-Signature-256` against a webhook secret kept in Keychain, rejects bodies over 1 MB, and drops repeated `X-GitHub-Delivery` ids.
- **Nudge, never trust.** A valid delivery only triggers `launchctl kickstart` of the intake and review jobs, at most once every 30 seconds. The jobs then read GitHub themselves, exactly as when polling. Nothing in the payload is executed, stored or sent to a model.
- **Polling stays.** If the tunnel or receiver is down, the 5-minute jobs still catch everything.

The risk is the public endpoint itself: it is a door into a machine that runs coding agents. Keeping the receiver to signature checking plus a nudge keeps that door narrow.

### Phase C: approvals, visibility and veto (after step 4)

Plan approval is done by the approver agent (step 4), not by Kenny, so this phase is about seeing those approvals and being able to veto them. Rejections and blocked plans already reach OpenClaw as `attention.required`; approvals will follow as `github.activity` once that type exists. Kenny's veto works from either side: `bot:stop` on GitHub, or rejecting in OpenClaw, which the bot mirrors to the issue as `bot:stop`.

The earlier version of this phase had Kenny approving plans with `/approve <hash>` comments. It is kept below for reference, in case a repository ever needs a person in the loop:

- **From GitHub.** The worker bot posts the plan with the first 8 characters of its hash and asks for `/approve <hash>` or `/reject <hash>`. When intake sees that comment from `kennylhilljr` (checked by author, never from anyone else), it copies the binding fields from the pending `approval.requested` event, adds `decision` and `decided_by: "kennylhilljr via GitHub"`, and writes the file into the decision inbox the same way the plugin does (temp file with mode 0600, fsync, rename). A hash that doesn't match the pending request is answered with a comment and not written; if the plan changed, the old approval cannot bind to the new one. A 👍 reaction is not enough on its own, because it carries no hash.
- **From OpenClaw.** Kenny decides in OpenClaw as today. On the next pass the bot sees `approval.resolved` in the event log and posts "Approved in OpenClaw by Kenny" (or rejected) on the issue, so the GitHub thread stays complete.

The runtime's validation is unchanged either way: binding fields, plan hash and replay protection decide whether an approval counts. One timing caveat from the plugin README: the runtime consumes inbox files only in `approvals approve`, `approvals reject` or `DecisionInbox.process`, so a decision written from GitHub waits until one of those runs. Step 4's runner should call `DecisionInbox.process` on each pass.

### Bridge build order

1. Phase A writer in `iwb` with the four `attention.required` moments, then in `prbot` for review findings.
2. `github.activity`: add the type to the runtime's `EVENT_TYPES` and the plugin, then emit it.
3. Phase C once step 4 creates real runs.
4. Phase B only if the 5-minute delay turns out to matter.

## iwb scan

The pipeline only works on the issues Kenny writes. `iwb scan` is a read-only pass that looks over a repository for improvements, so the bots can propose work too. It files each finding as a `bot:proposed` issue, and Kenny decides which ones get built by adding `bot:work`. The model run itself is read-only and writes nothing to GitHub; only the filing step opens issues. The model also gets the P1 and P2 findings from the repository's bot reviews in the last 90 days (`scan.review_bot_logins`), so it can propose a `repeat-review` lint rule, hook or test for a kind of bug that keeps coming back. A failed read of the reviews is logged and the scan runs without them. README.md has the details.

**Which repositories, and how often.** Only repositories listed in `scan_repos` in `config.json`, so scanning is off by default. Each one is scanned at most once every `scan_interval_days` (default 7). `iwb tick` checks the list after approval and scans the first due repository, at most one per pass, so no extra launchd job is needed. A paused config scans nothing, not even by hand. `iwb scan` runs it by hand over the whole list, or `--repo` over one repository, listed or not.

**One scan per repository at a time.** The marker dedup checks GitHub and then creates the issue, and a scan holds its model call for minutes, so two scans of one repository at once (the scheduled one in `tick` and `iwb scan`, or two `iwb scan` runs) would both find the marker missing and file it twice. `tick.lock` does not cover `iwb scan`, so each scan takes the repository's own scan lock under `locks/`, non-blocking, from the due check through filing. A scan that finds it held logs that another scan is running and returns without cloning, running a model or filing.

**The record.** Each repository has `state["_scan"][repo] = {at, failed_at, next_eligible_at}`:
- `at` is when the last usable scan finished with every kept finding filed or found already filed.
- `failed_at` is set when the clone or the model CLI fails, including a CLI that will not start. It is also set when a finding could not be checked or filed. All of these are transient failures, so `at` stays where it was.
- `next_eligible_at` is set when the model gives two unusable answers in the same run. It is one interval ahead, so a model that cannot follow the format does not run every tick.

**Precedence.** The first rule that applies decides whether a scan runs:
1. `--force` always runs, ignoring the backoff.
2. `failed_at` waits one hour, for scheduled and manual scans alike. A usage limit or outage is not retried every five minutes.
3. A manual scan runs.
4. `next_eligible_at`, when it is set, decides a scheduled scan.
5. Otherwise a scheduled scan waits the interval after `at`.

A usable answer whose findings were all filed sets `at` and clears the other two fields. `--dry-run` prints the kept findings as JSON and the issues it would file, posts nothing and saves no state.

**Read-only.** One model run per repository, in `iwb`'s own shallow clone, removed afterwards. The worker bots take turns. The run has the same restrictions as analysis:
- Claude gets only `Read Grep Glob` and `Agent` for read-only subagents, with Bash, Edit, Write and the web tools disallowed and no MCP servers (`--strict-mcp-config` with no config). `--tools` limits its built-in tools to Read, Grep, Glob and Agent, and `disableAllHooks` turns hooks off.
- Codex runs with `-s read-only`; its `multi_agent_v2` subagents run under the same sandbox. It loads none of the user's MCP servers or plugins, and no Codex apps or web search (`--ignore-user-config`, `-c web_search="disabled"`, `--disable apps`, `--disable plugins`; see Safety).

The prompt asks for every improvement, large or small, in fixed categories: stale docs and comments, missing or hollow tests, dead code and unused config, missing CI checks, outdated or vulnerable dependencies, and agent setup. The answer is one JSON block of findings. Each finding has a title, category, area, root cause, evidence, why, suggested change, acceptance, confidence and fingerprint (`category:path:slug`). An unreadable answer is asked for once more.

**What is kept.** Findings with confidence at least 80. When findings share a fingerprint, only the one with the highest confidence is kept, and the kept findings are sorted by confidence. Model text is passed through the same token redaction as comments before it is logged, printed or filed.

**Filing.** Every kept finding is filed, highest confidence first, with no cap. The worker bot that ran the scan opens the issue with the label `bot:proposed`. The label is created by the scanner and is not one of the status labels, so `post()` never strips it. The body has the finding, its evidence, why, the suggested change and acceptance criteria, then the hidden marker `<!-- iwb-scan:<fingerprint> -->`. HTML comments in model text are escaped, so a finding cannot carry another finding's marker.

Every filed issue also carries one hidden block: `<!-- iwb-scan-meta: {"category": ..., "area": ..., "root_cause": ..., "members": {...}} -->`. On a combined issue the block describes the group. `area` and `root_cause` are the values all members share, or null when they differ. `members` gives each member's area and root cause by marker key. `<` and `>` inside the JSON are escaped, so model text cannot end the comment.

**Combining.** Similar findings go into one issue, for example five stale sections of one README, or the same missing timeout in three callers. Two findings are compatible when they have the same `category`, and either the same `area` or the same non-null `root_cause`. The rule is pairwise: a group is valid only if every pair in it is compatible. Compatibility is not transitive. (X, R) and (Y, R) share a cause, and (X, R) and (X, S) share an area, but (Y, R) and (X, S) share neither.

The model proposes groups with a `group` key, and `iwb` checks them. From each proposed group it keeps the largest valid subset, then the largest valid subset of what is left, and so on. Findings that fit nowhere are filed on their own. A valid group either shares one area, or has more than one area and then shares one root cause, so the largest subset is the biggest such bucket. A group holds at most 8 findings, because a plan can have at most 8 units. Larger groups are split by area: whole areas are packed together, and an area with more than 8 findings is cut into chunks. Any part of a valid group is still valid. A combined issue lists each finding as a checklist item with its own evidence and its own marker on the checklist line, so the duplicate check still works per finding.

**Appending.** A new finding, or a group, can be added as checklist items to an open issue filed by an earlier scan. The issue must have `bot:proposed`, must not have `bot:work`, and must have room for 8 members in total. The new findings must be compatible with **every** existing member. The members are read from the meta block plus the checklist markers. An issue without a readable meta block is never a target. Candidates come from an issue search for open `bot:proposed` issues carrying the meta block. When the search errors or none of its hits passes these checks, the paginated listing from the dedup step is checked instead. An issue with `bot:work` is never edited, because its plan was approved against that body, so the finding becomes a new issue. Issues filed earlier in the same run are not targets: within a run, the model's groups decide. A closed combined issue keeps each of its members from being filed again, through their markers.

**Dedup by marker.** GitHub, not the state file, is the memory. A finding is not filed while an issue in the same repository carries its exact marker, open or closed: closing a proposal means "don't do it". A marker on a pull request does not count. The same fingerprint in two repositories is two findings. The check runs in two steps:
1. An issue search (`is:issue`, with an explicit `--jq` projection) whose hits are checked for the exact marker in their bodies.
2. When the search errors or has no exact match, the authoritative fallback: every issue in the repository (`state=all`, paginated, pull requests skipped), listed once per scan.

When the fallback errors too, the finding is skipped and logged. The scan sets `failed_at` and leaves `at`, so it runs again after an hour. A finding is never filed blind.

**Intake.** Intake leaves an issue labeled `bot:proposed`, or opened by a worker bot, alone until Kenny adds `bot:work`. That holds even if the bot is listed in `trusted_openers`, and only Kenny's `bot:work` counts, as for any other opener.

## Repository checks

`scripts/check.py` is the one check for this repository, locally and in CI. It byte-compiles `iwb` and every Python file under `tests/` and stops there on a syntax error, then runs unittest discovery with a fresh `TMPDIR` under `/tmp` and `PRBOT_PATH` set to the bundled `tests/prbot_stub.py`, so no sibling pr-review-bots checkout or credentials are needed. The GitHub Actions workflow that runs it on every pull request and push to main is `.github/workflows/tests.yml`, documented in [docs/ci.md](docs/ci.md); `.github/workflows/**` is always blocked for bots, so changes to it go through a PR Kenny merges.

`.github/workflows/backup-review.yml` reviews PRs that `prbot watch` has left unreviewed for two hours, as claude[bot] through the Claude Code GitHub Action. The repository is public and the job holds `CLAUDE_CODE_OAUTH_TOKEN`, so it reviews same-repository PRs only (`isCrossRepository` is false, checked when the PR is picked and again before Claude runs), checks out the default branch rather than the PR head, and gives Claude the PR as diff text in `$RUNNER_TEMP`. Claude Code loads `CLAUDE.md` and `.claude/settings.json` hooks from its working directory, and a head checkout would let a PR supply both. Actions are pinned to full commit SHAs. `id-token: write` stays because the action exchanges the OIDC token for the App token that posts the review.

## Where it lives

A new repository, `issue-worker-bots`, holds the intake watcher, the analysis prompt and its output schema, the clarity gate, and the glue that starts orchestrator runs and opens PRs. It depends on two existing pieces:

- `openclaw-ecc-orchestrator` for plans, routing, worktrees, escalation and budgets;
- `pr-review-bots` (`prbot`) for App identities, tokens, commits, pushes and reviews.

## Build order

1. Generalize `prbot` bot names; register `claude-dev-gh` and `codex-dev-gh`.
2. Intake watcher with the opener and label rules, posting only the "picked up" comment. Run it for a few days.
3. Analysis step that posts questions or a plan, with no coding yet. Check plan quality on real issues.
4. Clarity, policy and red-check gates, agentic clarification and plan approval, then orchestrator runs and draft PRs on one low-risk repository. Gates and approval are step 4a, on main behind `approval_live`; coding and PRs are step 4b, behind `coding_live`, piloted on `kennylhilljr/ecc-customization`. Agentic clarification is not built yet.
5. Review hand-off, the repair round and the gated merge (built; on with `auto_merge`).
6. Turn on more repositories, then measure escalation rates and adjust the model table.

## Decisions (2026-10-29)

Kenny's answers to the open questions:

1. App names stay `claude-dev-gh` and `codex-dev-gh`.
2. The trigger stays as built: issues opened by Kenny or a trusted opener, or `bot:work` added by Kenny.
3. Policy gate: the always-blocked paths are `.github/workflows/**`, `**/.env*`, `**/*.pem`, `**/*.key`, `**/*.p12`, `**/*.pfx`, `**/secrets/**`, `**/.aws/**`, `**/.netrc`, `**/.npmrc` and `**/.pypirc`, plus the files that execute or steer later agent, hook or package-manager runs: `**/.claude/**` except the repository's own `.claude/skills/` (the shared skill links stay protected), `**/.codex/**`, `**/AGENTS.md`, `**/CLAUDE.md`, `**/.mcp.json`, `**/.husky/**` and `**/.pre-commit-config.yaml` (#104). A merged change to one of those would run or instruct every later analysis and coding run without a human check. Each repository can add its own in `~/.config/issue-worker-bots/config.json` under `"policy": {"owner/repo": [globs]}`. The seed list for `kennylhilljr/ecc-customization` is `bootstrap.sh`, `stack.conf` and `machine/**`.
4. Coding runs only in repositories listed in `"coding_repos"` in `config.json`; the pilot is `["kennylhilljr/ecc-customization"]`. Elsewhere a plan waits with a note.
5. The review bots keep contents write. Agents commit and push through `prbot git claude|codex`, and the `cross-review` skill depends on it.
6. No webhooks for now.
7. One `github` OpenClaw run stays.

Step 4a's approval policy as built on main (docs-only and tiny mechanical plans approved by rule, a cheap model for normal code, the strongest model for tier 2 or high risk) was kept as it is.

Choices made while building step 4b, where the design left room:

- `coding_repos` defaults to empty and `coding_live` to false, so nothing is coded until Kenny sets both.
- One parser reads `policy` for both the plan gate (4a) and the check after the run (4b). It takes decision 3's form, a list of globs, and step 4a's older form, `{"deny_paths": [...], "allow_paths": [...]}` regexes. Either replaces the seed list. `allow_paths` exempts a path from the repository's own rules only, never from the built-in ones (the always-blocked globs plus credentials and SSH key names). A malformed entry protects every path until it is fixed. Any other key (a typo such as `deny_path`), a pattern that isn't a non-empty string, or a bad regex counts as malformed. For every repository the built-in rules also protect the shared skills submodule (skills-catalog SUB-9): `.gitmodules`, `.agents/skills/shared` and anything under it, and `.claude/skills/<name>` for each name in the `skills` array of the clone's pinned `.agents/skills/shared/catalog.json` (read as data; only names matching the catalog's CAT-2 pattern count). The plan gate before the approval clone sees the first two; after the clone the plan is checked again with the shared names. The merge gate checks the PR's files against the names in the fresh clone of its head, before it merges. The work clone's names are read before any agent runs in it, and the check after the run uses those, never the result. A project's own `.claude/skills/<other>` stays open. Only the catalog's bump PR changes these paths, and the merge gate hands it to Kenny.
- The orchestrator runs with its own state directory and worktree root under `~/.local/state/issue-worker-bots/`, so the bots never contend with Kenny's own runs, and the run's events stay out of OpenClaw's run list (decision 7).
- The PR gets one commit by the worker bot holding the run's whole result, rather than the orchestrator's per-unit commits, so GitHub shows the worker bot as the author and the cross-review routes by it.
- A coding run can take hours, and launchd does not start a new pass while one is running, so intake and analysis wait during a run. Running coding as a separate job is the fix if that delay matters.
