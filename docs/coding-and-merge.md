# Plan approval, coding and merge

This page holds the detail for the later steps of the pipeline: the checks on a plan (step 4a), coding (step 4b) and the review, repair and merge loop (step 5). The overview is in the [README](../README.md) and the reasoning is in [`DESIGN.md`](../DESIGN.md). Step 4a runs when `approval_live` is set, step 4b when `coding_live` is set, and step 5 when `auto_merge` is set. The queue-driven way to run these jobs is in [event-queue.md](event-queue.md).

## Checks on a plan

Plans are checked before posting: 1 to 8 units, unique ids, every work-unit field present, files and acceptance commands on every unit, dependencies that exist, and a `budget.maximum_cost_usd` above 0 on every unit. The orchestrator treats that field as a hard limit per unit and stops a unit whose cost has reached it, so 0 or no value means the unit never gets a first attempt. The planner's example unit and prompt use `max_cost_usd_per_issue` from `config.json` (default 5) for it.

### Red check and acceptance run

The red check and the acceptance run on a PR head start each command, and finish, from the clone's base captured before the first command. A command that deinitializes the shared skills submodule or checks out another commit does not change what the next command sees. `iwb` resets HEAD to the captured commit, cleans the tree (untracked nested repositories included) and re-initializes the submodule from its cached objects without any network (`git submodule update --init --no-fetch`, every transport refused).

The clone's `.git` is treated as untrusted after a command. Before changing anything, restoration refuses:

- a configured filter program (`filter.*.smudge`, `clean` or `process`, includes followed);
- a `core.worktree` that moves a work tree;
- a `.git` or submodule git directory that was removed, moved or redirected;
- a submodule `.git` file that points anywhere else (one removed by `git submodule deinit` is restored).

Git then runs under the commands' own sandbox profile (no network or home folder; writes next to the clone and in the system temp folders), without hooks, fsmonitor or any transport, pinned to the captured directories, after the config and attributes files are put back to their captured contents. If any of that fails, the run stops with the reason: no later command runs, the approval is retried on a later pass, and an acceptance run hands the PR to Kenny without merging. See "Restoring the base between commands" in `DESIGN.md`.

### Sending a plan back

In step 4a a plan can go back to the planner twice at most: once when `lint-plan` or the fixable gates reject it (a shell in an acceptance command, a unit cost limit of 0), and once when the reviewer answers `revise`. The two budgets are separate, so a plan that failed lint once still gets the reviewer's revision. A second send-back of the same kind marks the issue `bot:blocked`.

A send-back that the per-pass analysis limit holds, or whose analysis fails, is still replanned on a later pass: the request is cleared only once a new analysis is posted. While a send-back is pending (the latest approval comment is "Plan needs changes" and no newer plan exists), the next analysis must post a revised plan or questions. Its prompt says so, and a no-code answer counts as an unusable answer instead of labelling the issue `bot:no-code`. Only a new plan ends this state; questions answered in between or removing a label do not.

If the tries run out that way, the issue gets `bot:needs-kenny` instead of `bot:blocked`. Removing that label analyzes again and, unlike removing `bot:blocked`, keeps both send-back budgets. A state entry written before the split has only `revisions`, which counts as the reviewer's revision. Removing `bot:blocked` resets both budgets.

## Coding (step 4b)

### Shared skills

A repository that carries the skills catalog as a submodule at `.agents/skills/shared` gets it in every `iwb` clone. Each clone recurses into submodules over https only (`--recurse-submodules --shallow-submodules`, file, ext and other transports refused). The harness then checks it: the submodule URL must be exactly `https://github.com/kennylhilljr/skills-catalog.git` (else the run stops with `submodule URL not allowed`), and `catalog.json` must be there at the pinned commit (else `shared skills missing`). The log records `shared skills: <commit>`, or `shared skills: none` for a repository without the submodule. If the submodule fetch fails with the bot token, it is retried once with an empty credential helper and no token. See "Shared skills submodule" in `DESIGN.md`.

### What a coding run does

`iwb code` takes the plans that step 4a approved, as many as there are free coding slots (see "Parallel runs" below). The plan file must be unchanged since the approval, and the repository must be listed in `coding_repos`.

The worker labels the issue `bot:in-progress` and runs the orchestrator in `iwb`'s own clone of the repository: `ecc review-plan --approve` with the approving review bot as operator, `ecc create-run --yes --review-id`, then the same pair for `ecc drive`, with `bot/<n>-<slug>` as the target branch.

The branch is then fetched into a new repository that `iwb` makes (no hooks, no config from the clone or the home folder). There the changed files are checked against the plan's scope and the protected paths, committed once as the worker bot, and pushed to the `bot/` branch on `https://github.com/<owner>/<repo>` only. The clone the agents worked in never sees a token.

A draft PR with `Closes #<n>` and `agent:claude` or `agent:codex` is opened and marked ready, so `prbot watch` reviews it, and the issue gets `bot:pr-open`. A run that stops, or changes a file it shouldn't, gets `bot:blocked` and nothing is pushed.

An approved plan with a unit whose `budget.maximum_cost_usd` is 0 or missing is never handed to `create-run`, because it could only stop with `needs_owner`. The approval pins the plan file, so `iwb` leaves it as it is and labels the issue `bot:blocked`; removing the label replans the issue. Nothing is merged in this step; step 5 decides that.

### Settings

These live in `~/.config/issue-worker-bots/config.json`. Nothing is coded until `coding_live` and `coding_repos` are both set.

```json
{
  "coding_live": true,
  "coding_repos": ["kennylhilljr/ecc-customization"],
  "policy": {"kennylhilljr/ecc-customization": ["bootstrap.sh", "stack.conf", "machine/**"]},
  "ecc_config": {"certifications": "~/.local/share/openclaw-ecc-orchestrator/runtime/.orchestration/runtime/cert-latest.json"}
}
```

| Key | Default | Meaning |
| --- | --- | --- |
| `coding_live` | false | `tick` runs `iwb code`. |
| `coding_repos` | none | Repositories where approved plans are coded. Elsewhere the worker posts one note and the plan waits. |
| `auto_merge` | false | Step 5 in each coding pass: one repair round on P0-P2 findings, then the gated squash merge (see "Review, repair and gated merge" below), for PRs in `coding_repos`. |
| `test_commands` | none | `{"owner/repo": ["command", ...]}`: run on the PR head with the plan's acceptance commands before a merge. Run without a shell, sandboxed, with no network. Like the red check, each command starts from the clone's captured base. |
| `policy` | the seed list above for `ecc-customization` | Protected globs per repository. See "Protected paths" below. |
| `ecc_config` | certifications and catalog from the orchestrator runtime | Orchestrator config keys for the run (for example `repo_checks`). Coding waits, without posting, while the certifications file is missing. |
| `code_concurrency` | 4 | Coding and repair runs going at once, across all repositories. |
| `max_parallel` | 3 | Of those, the most one runner CLI (`claude` or `codex`) codes at once. |
| `runner_fallback` | true | When the runner that would code a plan is at its usage limit, the other runner codes it instead of waiting, whatever the plan's approver; the PR's review comes from the family other than the runner that wrote the code, or its stand-in. `false` makes the plan wait for the reset; an agent named in `agents_off` hands its plans over either way. |
| `agents_off` | none | `{"codex": "2026-12-26T18:02:00-05:00"}`: the agent is off until that time (ISO 8601 with an offset), then comes back by itself. A malformed or past value means not off, and is logged. |
| `default_agent` | none | `"claude"` or `"codex"`: takes new issues without an `agent:` label, instead of taking turns. |
| `stand_in_models` | `sonnet` / `gpt-5.6-sol` | Per agent, the model that approves plans of its own family while the other agent is off, always at high effort: `{"claude": {"model": "sonnet"}}`. If it is the model that wrote the plan, the next one that differs is used. |
| `analysis_concurrency` | 3 | Analyses per pass, run at the same time. |
| `analysis_cap_per_issue` | 6 | Analyses one issue may get in 24 hours before it is labeled `bot:needs-kenny` (1 to 500). |
| `analysis_daily_limit` | none | Analyses across all issues in 24 hours; past it, issues wait for a later pass (1 to 500). |

### Protected paths

The `policy` key holds protected globs per repository. The plan gate and the check after the run read it the same way. It applies on top of these built-in rules:

- `.github/workflows/**`, `**/.env*`, `**/*.pem`, `**/*.key`, `**/*.p12`, `**/*.pfx`, `**/secrets/**`;
- credentials and SSH key names, `.aws/`, `.netrc`, `.npmrc` and `.pypirc`;
- files that run or steer later agent, hook or package-manager runs: `.claude/` (all but the repository's own `.claude/skills`), `.codex/`, `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, `.husky/` and `.pre-commit-config.yaml`, at any depth;
- the shared skills submodule: `.gitmodules`, `.agents/skills/shared` and the `.claude/skills/<name>` links for the skills in its pinned `catalog.json`.

The older `{"deny_paths": [regex], "allow_paths": [regex]}` form also works. `allow_paths` never opens a built-in path. Either form replaces the seed list. A malformed entry (another key, an empty pattern, a bad regex) protects every path.

### Parallel runs

A coding pass (`iwb code`, the hourly `tick`, the code queue job) holds `work.lock` only while it chooses work. It starts each coding run and each repair round as its own process, `iwb code --job <file>`, and returns. The run then goes on for hours without the lock.

Each run holds two locks under `~/.local/state/issue-worker-bots/locks/` for its whole life, its issue's and its repository's. The pass takes them before starting the process and the process inherits them, so the kernel releases them when the run ends however it ends. That gives at most `code_concurrency` runs, at most `max_parallel` per runner, and never two runs in one repository. An issue labeled `bot:in-progress` whose issue lock is free has lost its run and is blocked as interrupted; one whose lock is held is left alone.

When a run ends it starts a coding pass of its own (with `coding_live`), so a freed slot is used at once and open PRs are looked at. Merges (step 5) still run inside the pass, one at a time under `work.lock`. Each run saves only the fields of its own issue's state entry that it changed, under `state.lock`, so runs and passes saving at once keep each other's changes.

A plan whose runner is off is handed to the other runner on the next pass, and the "Coding started" comment says so. The plan's approver does not matter: a `codex` plan approved by `claude-pr-gh` can be coded by `claude`, and a `claude` plan approved by `codex-pr-gh` by `codex`. What keeps the families apart is the PR's review, not the plan's approval.

The worker bot and its branch stay the same. The PR is labeled `agent:<runner>` with the runner that wrote the code. Its cross-review comes from the other family than that runner, or from a stand-in while that family is off, and the merge waits for that review. The repair round is written by that runner too, and waits for that runner rather than switching. When a reviewing runner (not the author) hit its limit, the next run's policy leaves it out; under a repository's own policy the plan waits for the reset.

### When one agent is off

An agent is off until the time `agents_off` gives it, and also, by itself, after its CLI reports a usage limit: until the reset time in the message ("try again at Dec 26th, 2026 6:02 PM", local time), at least 1 hour and at most 7 days, or 1 hour when it names none. It comes back without anyone changing anything. Until then the other agent keeps the pipeline moving, the same way for either one:

- **New issues** go to the agent that is on, also those labeled for the other one; the pick-up comment says why.
- **Analysis.** An issue of the off agent is analyzed by the other one, which owns the issue once its answer is posted. Plans that exist are kept, and so is this work after the agent comes back, even with its `agent:` label still on the issue; take the label off and add it again to switch the worker. An agent that is off never uses up `analysis_concurrency`.
- **Approval.** A plan whose usual approver is off is judged by the planner's own family: its review bot, with another model than the planner's (`stand_in_models`). The comment has a `Stand-in approval:` line. The policy gate, `lint-plan` and the red check are the same.
- **Coding and repair.** A run asks no certification of an agent that is off, and the orchestrator policy that `iwb` writes leaves that agent out, so the author's CLI also reviews inside the run (`review_independence: persona`). A repository's own `.orchestration/config.yaml` is used as it is.
- **Merge gate.** While the usual reviewer is off, a review of the head commit by the code author's own review bot counts. After the reviewer is back, such a review counts only if it has `prbot`'s one `Stand-in review:` line and was posted while `iwb` saw the reviewer as off. A review of the head by the usual reviewer always goes first. Every other condition of the gate is the same.

The repair round of a PR written by the off agent waits until it is back. With both agents off, analysis, model approvals, coding and scans wait. Set `agents_off` in the `prbot` configuration too: each tool reads its own.

## Review, repair and gated merge (step 5)

With `"auto_merge": true`, every coding pass (under `work.lock`, after any coding) looks at each issue whose PR is open. A worker's PR is squash-merged by `iwb`, as the worker bot and only while its head is the reviewed commit, when all of these hold:

- it is the worker bot's own non-draft PR from a `bot/` branch and GitHub can merge it cleanly;
- the latest cross-review by the other agent's review bot (or its stand-in, see "When one agent is off") reviewed the head commit and has no P0, P1 or P2 findings (P3 findings pass and are listed in the merge comment; a sentence saying there are none, such as "No P1 or P2 findings", is not a finding);
- the plan's acceptance commands and the repository's `test_commands` pass on a fresh clone of the head (none determinable means no merge);
- no changed file is a protected path;
- no check run or commit status on the head is failing or pending.

If the review of the head has P0-P2 findings and no repair round has run for the PR, the worker runs one. Each finding becomes an orchestrator unit with the finding as its instructions (and a test for the failing case it describes as part of the work), the plan's files as scope, the plan's acceptance commands as acceptance, and the tier of the plan units it names. The round starts from the PR head in `iwb`'s own clone, goes through the same scope and protected-path check, and is pushed as one more commit by the worker bot to the same `bot/` branch, where `prbot watch` reviews the new head.

No review of the head yet, checks still running, or GitHub still computing mergeability means the PR waits for a later pass. Anything else labels the issue `bot:needs-kenny` with one paragraph saying why, and `iwb` does nothing more with it. That covers findings left after the repair round, a failed repair, a failing command, a protected path, a failing check, a conflict, and a PR that isn't the worker's.

After a merge the issue gets a comment and `bot:done`; a PR Kenny merges himself gets the same. A closed issue gets no repair round, merge or hand-off. Before a failed repair round or acceptance run hands the PR to Kenny, `iwb` reads the PR and issue again: a PR merged meanwhile gets `bot:done` instead of `bot:needs-kenny`. One merge (with its acceptance run) per pass; a repair round counts as the pass's coding run. `bot:stop` on the issue or `"paused"` leaves the PR alone.

## Orchestrator policy and checkout

Each run also gets an orchestrator policy, `~/.local/state/issue-worker-bots/repos/<owner>__<repo>.policy.json`, passed as `--policy-file`. The worker's own CLI authors (`author_providers`), Claude and Codex may review, except one that is off (`allowed_providers`, with `review_independence: persona`), and `cli_models` names each tier's model from "Model choice" in `DESIGN.md`. Budgets follow `max_cost_usd_per_issue`. Without a policy the orchestrator has no Tier 0 model, and every run stopped with `no eligible certified runner for tier 0 (economical) as author`. A repository's own `.orchestration/config.yaml`, or `policy_file` in `ecc_config`, replaces it.

The orchestrator is `../openclaw-ecc-orchestrator/bin/ecc` (override with `IWB_ECC`). Before coding, `iwb` fetches that checkout (or `ecc_path` from `config.json`). If it is on branch `main`, has no changes to tracked files (untracked files are fine) and is only behind `origin/main`, `iwb` fast-forwards it with `git merge --ff-only` and logs it. Otherwise, if `HEAD` is not `origin/main`, coding waits with a log line saying so; `iwb` never resets, stashes or switches branches there. Its state, worktrees and `iwb`'s clones live in `~/.local/state/issue-worker-bots/` (override with `IWB_WORK`), apart from Kenny's own orchestrator runs.
