![issue-worker-bots: claude-dev-gh and codex-dev-gh picking up issues](docs/assets/readme-header.webp)

<p align="center">
  <img alt="Python 3.9+" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Runtime dependencies: Python standard library" src="https://img.shields.io/badge/runtime%20dependencies-standard%20library-0F172A?style=flat-square">
  <img alt="Tests: unittest" src="https://img.shields.io/badge/tests-unittest-22C55E?style=flat-square">
  <img alt="Bots: claude-dev-gh and codex-dev-gh" src="https://img.shields.io/badge/bots-claude--dev--gh%20%C2%B7%20codex--dev--gh-5F72F6?style=flat-square">
</p>

# issue-worker-bots

Two GitHub Apps, `claude-dev-gh` and `codex-dev-gh`, and the tooling around them. They pick up issues in Kenny's repositories, plan the work with a strong model and, once coding is switched on, write it with the cheapest model that fits and open a pull request as a bot. The other agent's review bot from [pr-review-bots](https://github.com/kennylhilljr/pr-review-bots) reviews every pull request they open.

Everything runs locally through one command, `iwb`, on a launchd timer. It signs in through `prbot`, so every comment, label and commit shows a bot, never Kenny. This repository is for Kenny and the agents that maintain the pipeline. [`DESIGN.md`](DESIGN.md) describes the whole pipeline and the reasoning behind each choice.

## Project status

Status below comes from [`DESIGN.md`](DESIGN.md) and the code. Which switches are on for a given machine lives in that machine's `~/.config/issue-worker-bots/config.json`, which this README does not read.

Intake and analysis are live. Plan approval (step 4a) and coding (step 4b) are built but stay off until `approval_live` and `coding_live` are set, so an issue stops at a posted plan until then. The merge step (step 5) is built and runs only when `auto_merge` is set. Coding has not run live yet; the pilot repository is `kennylhilljr/ecc-customization`.

| Build step | Status |
| --- | --- |
| 1. Worker Apps (`claude-dev-gh`, `codex-dev-gh`) | Done. Installed on all of Kenny's repositories with contents, issues and pull requests read and write. |
| 2. Intake watcher | Live. Trusts Kenny and `openclaw-ops-assist[bot]`. |
| 3. Analysis step | Live. `iwb tick` runs intake, then up to three analyses at once. |
| 4. Gates, plan approval, orchestrator runs, draft PRs | 4a (gates and approval) is built and runs when `approval_live` is set. 4b (coding and draft PRs) is built and tested with fakes, and runs when `coding_live` is set. |
| 5. Review hand-off, repair round, gated merge | Built and tested with fakes. Runs when `auto_merge` is set, with `coding_live`. |
| 6. More repositories and model tuning | Not started. |

## How it works

```mermaid
flowchart LR
    KENNY["Issue opened by Kenny or a trusted opener"] --> INTAKE["iwb intake, every 5 minutes"]
    INTAKE --> QUEUE["Worker bot comments, adds bot:queued"]
    QUEUE --> ANALYZE["iwb analyze: strongest model, read-only clone"]
    ANALYZE --> NOCODE["bot:no-code"]
    ANALYZE --> QUESTIONS["bot:needs-info"]
    ANALYZE --> PLAN["bot:planned, plan in orchestrator format"]
    PLAN --> STEP4["Step 4: gates, agent approval, orchestrator run, draft PR (switched off by default)"]
    QUESTIONS --> OPENCLAW["OpenClaw attention event"]
    PLAN --> OPENCLAW
    INTAKE --> PRBOT["prbot: one-hour token for one repo"]
    ANALYZE --> PRBOT
    PRBOT --> GITHUB["GitHub, as claude-dev-gh or codex-dev-gh"]
```

Reads go through the worker bot's token too, so the bots see exactly the repositories they are installed on.

Where this repository fits: [openclaw-ecc-orchestrator](https://github.com/kennylhilljr/openclaw-ecc-orchestrator) supplies plans, routing by tier, worktrees, escalation and budgets. [pr-review-bots](https://github.com/kennylhilljr/pr-review-bots) supplies App identities, tokens, commits, pushes and cross-review. This repository supplies the loop that connects an issue to those two.

## Requirements

The setup is macOS only: it uses Keychain, launchd and `sandbox-exec`.

| Dependency | Required | Purpose |
| --- | --- | --- |
| Python 3.9 or newer | Yes | Runs `iwb` and the tests. CI runs 3.9 and 3.13. |
| [pr-review-bots](https://github.com/kennylhilljr/pr-review-bots) | Yes | `prbot` signs in as the worker Apps and supplies tokens. Expected next to this repository, or set `PRBOT_PATH`. |
| `gh` (GitHub CLI) | Yes | Every read and post goes through it. |
| `openssl` | Yes | Signs the App login (RS256), through `prbot`. |
| macOS Keychain (`security`) and launchd | Yes, for the timer | Hold the App keys and run `iwb tick` every 5 minutes. |
| `claude` CLI | For Claude analysis | Runs `opus` at high effort, read-only. |
| `codex` CLI | For Codex analysis | Runs `gpt-6-astra` at high effort, read-only. |
| [openclaw-ecc-orchestrator](https://github.com/kennylhilljr/openclaw-ecc-orchestrator) | For OpenClaw events now, coding later | Its event writer carries plans and questions to OpenClaw; its runs do the coding in step 4. |

There are no third-party Python packages. The tests use the standard-library `unittest` runner.

## Quick start

Clone the repository next to `pr-review-bots` in `~/Documents/GitHub`:

```bash
git clone https://github.com/kennylhilljr/issue-worker-bots.git ~/Documents/GitHub/issue-worker-bots
```

Run the checks, then print the command list:

```bash
cd ~/Documents/GitHub/issue-worker-bots && python3 scripts/check.py && ./iwb --help
```

`scripts/check.py` compiles `iwb` and the tests, then runs the suite with a fresh `TMPDIR` and `PRBOT_PATH` set to the bundled `tests/prbot_stub.py`, which the tests need. A bare `python3 -m unittest discover -s tests` without them can fail on a fresh checkout. See [docs/ci.md](docs/ci.md). The tests fake GitHub, the models and the orchestrator, so they need no network or credentials. The red-check tests run real commands under `sandbox-exec` and skip when that is unavailable.

### Register the worker Apps (once)

The App specs, including each App's permissions, are in `bots/`. `prbot` registers them and stores the private keys in Keychain:

```bash
prbot register claude-dev --spec bots/claude-dev.json
```

```bash
prbot register codex-dev --spec bots/codex-dev.json
```

Then install each App on your repositories and upload its logo from `logos/` on the App's settings page.

### Trust more openers

Kenny's own issues are always picked up. Add other accounts, for example Kenny's ops bot, in `~/.config/issue-worker-bots/config.json`:

```json
{"trusted_openers": ["openclaw-ops-assist[bot]"]}
```

A trusted bot account's ordinary comments go into the analysis prompt but never start an analysis on their own, so a bot that answers the worker's comments can't loop with it. Its short commands (`replan`, `status`, `stop` and the rest of the table under "Talking to the bots") still work.

### Start the timer

To skip the issues already open, mark them as seen once before installing the job:

```bash
./iwb intake --baseline
```

Then install the launchd job, which runs `iwb tick` every 5 minutes:

```bash
./install-intake.sh
```

To remove the job, run `./install-intake.sh --uninstall`.

Files the job uses:

| Path | What it holds |
| --- | --- |
| `~/Library/Logs/issue-intake.log` | The log. |
| `~/.config/issue-worker-bots/config.json` | Settings (see "Settings" below). |
| `~/.config/issue-worker-bots/state.json` | State per issue. |
| `~/.config/issue-worker-bots/plans/` | Saved plans. |

State and plans are written through a temporary file and a rename. A state file that still isn't a JSON object when read again under `state.lock` is moved aside to `state.json.corrupt-<UTC time>` with a log line, and the pass starts empty. An approved plan whose file is missing or malformed fails only that issue; its event is deferred.

### Event-driven intake (proposed)

A second way to run the pipeline replaces the five-minute scan with queue jobs fed by OpenClaw's github-event-router. It is a proposal and nothing installs it by default. Reference: [docs/event-queue.md](docs/event-queue.md). Install and rollback steps: [launchd/README.md](launchd/README.md).

## Settings

`~/.config/issue-worker-bots/config.json` holds all settings. The table lists the ones named in this README. The full table with defaults, the policy format and `auto_merge` is in [docs/coding-and-merge.md](docs/coding-and-merge.md).

| Key | Effect |
| --- | --- |
| `trusted_openers` | Accounts whose issues are picked up besides Kenny. |
| `approval_live` | Turns on plan approval (step 4a) in `tick`. |
| `coding_live` and `coding_repos` | Turn on coding (step 4b), only in the listed repositories. |
| `auto_merge` | Turns on the repair round and gated merge (step 5). |
| `agents_off` | An agent that is off until a given time, for example `{"codex": "2026-12-26T18:02:00-05:00"}`. |
| `default_agent` | `"claude"` or `"codex"`: takes new issues without an `agent:` label, instead of taking turns. |
| `analysis_models` | Overrides the models used for analysis. |
| `analysis_concurrency` | Analyses run at once per pass (default 3). |
| `analysis_cap_per_issue` | Analyses one issue may get in 24 hours (default 6). |
| `analysis_daily_limit` | Analyses across all issues in 24 hours (no default). |
| `scan_repos`, `scan_interval_days` | Repositories for `iwb scan` and the days between scans (default 7). |
| `paused` | `true` stops all workers. |

Environment variables: `PRBOT_PATH` (the `prbot` script), `IWB_ECC` (the orchestrator's `ecc`), `IWB_WORK` (state and clone folder), `IWB_QUEUE_DIR` (issue queue folder).

## How an issue is handled

### Intake

`iwb intake` makes one pass over open issues on every repository the worker bots are installed on. An issue is picked up when Kenny or an account in `trusted_openers` opened it, or when Kenny himself added the `bot:work` label. Issues labeled `bot:skip`, issues assigned to a person, and pull requests are left alone. The chosen worker bot adds `bot:queued` and posts one comment.

The worker is chosen by an `agent:claude` or `agent:codex` label; otherwise `default_agent` in `config.json` takes it, or the two alternate when that is not set. While the chosen agent is off, the other one takes the issue (see [When one agent is off](#when-one-agent-is-off)). Each issue is picked up once: a hidden marker in the bot's comment prevents a second pick-up even if the state file is lost. A pass picks up at most 5 issues.

### Analysis

`iwb analyze` takes up to `analysis_concurrency` (default 3) picked-up issues per pass and runs their analyses at the same time. For each it clones its repository read-only with the worker bot's token, and runs the worker's strongest model on it (override the models in `config.json` under `analysis_models`). Only the issue and comments from Kenny, trusted openers and the worker bots, plus the review bots' plan verdicts, go into the prompt. Other people's comments are left out.

The model answers with exactly one of:

| Answer | Posted as | Label |
| --- | --- | --- |
| No code change needed | The reason | `bot:no-code` |
| Questions | Up to 5 questions | `bot:needs-info` |
| A plan | A unit table plus the full plan in orchestrator format, saved to `~/.config/issue-worker-bots/plans/` | `bot:planned` |

Plans are checked before posting (1 to 8 units, files and acceptance commands on every unit, and a cost limit above 0 on each). The checks are listed in [docs/coding-and-merge.md](docs/coding-and-merge.md). Two unusable answers mark the issue `bot:blocked`; removing that label tries again. A model failure such as an outage retries after an hour.

Each issue gets at most `analysis_cap_per_issue` (default 6) analyses in 24 hours. Replies, edits and `replan` past that label the issue `bot:needs-kenny`, with one comment and an OpenClaw attention event, instead of starting another analysis. Removing the label resets the count and analyzes again. A model that could not run (usage limit, outage, crash) is not counted. `analysis_daily_limit` (no default) caps analyses across all issues in 24 hours; issues past it wait for a later pass.

### Approval, coding and merge

After a plan is posted, step 4a checks it against policy and sends it to an approving agent. Step 4b then codes approved plans through the orchestrator in `iwb`'s own clone and opens a draft PR as the worker bot. Step 5 runs one repair round on the cross-review's P0 to P2 findings and squash-merges only when a clean review of the exact head commit, passing acceptance commands, no protected path and no failing check all hold. Anything else goes to Kenny with `bot:needs-kenny`. The details are in [docs/coding-and-merge.md](docs/coding-and-merge.md).

### When one agent is off

While Claude or Codex is out of usage, or named in `agents_off` in `config.json`, the other one does its work: it takes and analyzes the issues, codes the plans, and its review bot approves plans and reviews PRs as a stand-in that says so in the comment. The gates stay the same, and the agent comes back by itself at the given time. See [docs/coding-and-merge.md](docs/coding-and-merge.md#when-one-agent-is-off).

### Talking to the bots

Comment on an issue the bots picked up. Comments from Kenny and trusted openers are read on the next pass; everyone else's are ignored.

| Comment | What happens |
| --- | --- |
| `resume`, `continue`, `go`, `proceed`, `approve`, `lgtm` | The bot answers with the issue's current state: waiting for approval, approval or coding switched off, coding running or stopped, or a PR open or merged. No model run. |
| `replan` | A fresh analysis. The command counts as handled only once that analysis is posted, so a pass the analysis limit holds, or one where the model fails, tries again later. |
| `status` | The bot reports its last analysis. |
| `stop` | The bot adds `bot:stop` and does nothing more until it's removed. |
| Anything else | Treated as feedback: questions get answered, a plan gets revised. |

Commands may be prefixed with `@claude-dev-gh` or `@codex-dev-gh`. Editing the issue's title or body, switching `agent:claude` and `agent:codex`, and reopening the issue also bring the bot back. `"paused": true` in `config.json` stops all workers. The full list of triggers is under "Coming back to an issue" in [`DESIGN.md`](DESIGN.md).

### OpenClaw

Plans ready, questions posted and blocked issues appear in OpenClaw as `attention.required` events under one `github` run (Phase A of the bridge in [`DESIGN.md`](DESIGN.md)). They go through the orchestrator runtime's own event writer via `prbot`, and are skipped quietly if the runtime is not installed. All bots share one Slack identity, so each event's reason starts with the worker bot's GitHub App login, such as `[claude-dev-gh] blocked: owner/repo#12` (`[iwb]` if no worker bot applies). No-code answers and dry runs send nothing.

## CLI reference

`./iwb --help` prints the full text for every command. The summary:

| Command | What it does |
| --- | --- |
| `iwb tick` | What launchd runs: intake, then up to `analysis_concurrency` analyses at once, then step 4a when `approval_live` is set and step 4b when `coding_live` is set. |
| `iwb tick --from-queue DIR` | Intake, analysis and approval for only the issues named by event files in `DIR`, each once per run. Hands issues ready to code to `DIR-code`. Deletes a handled issue's files and moves the rest to `DIR-deferred` or `DIR-rejected`. Exits 1 if an issue failed, 2 if `DIR` is not a queue folder. |
| `iwb code --from-queue DIR` | Codes the issues handed off in `DIR`, with the same deferred and rejected folders. |
| `iwb code [--dry-run]` | Starts a coding run for each approved plan that has a free slot (each run opens its PR), then (with `auto_merge`) runs step 5 on open worker PRs. `--dry-run` prints what it would do. |
| `iwb intake [--dry-run] [--baseline] [--limit N]` | One pass over open issues; picks up at most N (default 5). `--dry-run` prints and saves nothing; `--baseline` marks the open issues as seen without commenting. |
| `iwb analyze [--dry-run] [--limit N]` | Analyzes up to N picked-up issues at the same time (default `analysis_concurrency`, 3) and posts a no-code answer, questions or a plan. |
| `iwb scan [--repo owner/repo] [--force] [--dry-run]` | A read-only scan of the `scan_repos` repositories (or `--repo`) that files each improvement it finds as a `bot:proposed` issue, unless one already has its marker; see [iwb scan](#iwb-scan). |

A `--dry-run` still signs in through `prbot` and reads GitHub, so it is not an offline test.

Status labels: `bot:queued`, `bot:no-code`, `bot:needs-info`, `bot:planned`, `bot:approved`, `bot:in-progress`, `bot:pr-open`, `bot:needs-kenny`, `bot:done` and `bot:blocked`. `bot:stale` is described in `DESIGN.md` but not built yet. `bot:stop` is set by Kenny. `bot:proposed` marks an issue `iwb scan` filed.

### iwb scan

`iwb scan [--repo owner/repo] [--force] [--dry-run]` runs a read-only model pass over a repository and files every improvement it finds as an issue: stale docs and comments, behavior with no test, dead code and unused config, missing CI checks, outdated or vulnerable dependencies, and missing or stale agent setup. It never changes code or opens PRs. The scan itself writes nothing to GitHub; only the filing step opens issues.

- Which repositories: only those listed in the `scan_repos` key of `config.json`. Scanning is off by default: without `scan_repos` nothing is scanned on a schedule.
- How often: each repository at most once every `scan_interval_days` (default 7).
- Scheduled: `iwb tick` scans the first repository in `scan_repos` order that is due, at most one per pass, after approval. Nothing is scanned while `config.json` has `paused`.
- By hand: `iwb scan` scans every repository in `scan_repos`, ignoring the interval. `--repo owner/repo` scans just that one, even if it isn't listed. `--force` also ignores the backoff after a failure. `--dry-run` prints the kept findings as JSON and the issues it would file, posts nothing and saves no state. Exits 1 if a scan failed or a finding was skipped.
- One scan at a time: a scheduled scan and `iwb scan` take the repository's scan lock (`locks/scan-<repo>-<hash>.lock` under `~/.local/state/issue-worker-bots/`) without waiting and hold it from the due check through filing. While another scan of the same repository holds it, the second one logs that a scan is already running and returns without cloning, running a model or filing, so two scans never file the same finding twice. Different repositories scan at once.
- When a scan is due: the state file keeps `state["_scan"][repo] = {at, failed_at, next_eligible_at}`. The first rule that applies wins:
  1. With `--force`, the scan always runs.
  2. After a clone, model, issue-read or filing failure, `failed_at` makes the next scan, scheduled or by hand, wait one hour.
  3. Two unusable answers in the same run set `next_eligible_at` one interval ahead. Scheduled scans wait for it; `iwb scan` by hand does not.
  4. Otherwise a scheduled scan waits the interval after `at`, the last usable scan whose findings were all filed.
- Read-only: the worker bots take turns. Claude runs with only `Read Grep Glob`, plus `Agent` for read-only subagents, and no MCP servers (`--strict-mcp-config`). `--tools` limits its built-in tools to Read, Grep, Glob and Agent, and `disableAllHooks` turns hooks off. Codex runs with `-s read-only` and `multi_agent_v2` subagents under the same sandbox, and with none of the user's MCP servers or plugins and no Codex apps or web search (`--ignore-user-config`, `-c web_search="disabled"`, `--disable apps`, `--disable plugins`). Before each Codex run `iwb` also checks the other configuration layers with `codex mcp list --json` (see Security boundaries). Both run in `iwb`'s own clone, which is removed afterwards. As in analysis, neither loads settings or hooks from the clone and both get the coding runs' scrubbed environment (see Security boundaries).
- Recent review findings: the model also gets the P1 and P2 findings from bot reviews and inline review comments on the repository's pull requests in the last 90 days. A comment's own `created_at` decides, or `submitted_at` for a review. Only comments by the logins in `config.json` `scan.review_bot_logins` count; the default is `["claude-pr-gh[bot]", "codex-pr-gh[bot]"]`. They are a compact list, newest first: PR, link, severity and a one-line summary, cut to 4000 characters. When the same kind of bug shows up more than once, the model is asked for a `repeat-review` finding that proposes the lint rule, hook or test that would stop it, with the review links as evidence. If the reviews can't be read, the scan logs one line and runs without them.
- What is kept: only findings with confidence at least 80. When two findings share a fingerprint, the one with the highest confidence is kept.
- Filing: the worker bot that ran the scan files every kept finding, highest confidence first, with no cap. Each issue is labeled `bot:proposed`. Its body holds the finding, evidence, why, the suggested change and acceptance, then the hidden marker `<!-- iwb-scan:<fingerprint> -->` and one hidden `<!-- iwb-scan-meta: {...} -->` block with the category, area and root cause. Model text is redacted, and any HTML comment in it is escaped, so it cannot fake a marker.
- Combined findings: the model may give findings the same `group` key. Two findings are compatible when they have the same category, and either the same area or the same non-null root cause. A group must be compatible in every pair. `iwb` keeps the largest valid subset of each proposed group, then the largest of the rest, and files whatever is left on its own. A combined issue lists its findings as a checklist, with each finding's own marker on its checklist line. A group holds at most 8 findings, because a plan has at most 8 units. Larger groups are split by area.
- Appending: a new finding, or a new group, is added as checklist items to an open issue only when all of these hold:
  - the scanner filed the issue in an earlier scan;
  - it is labeled `bot:proposed` and not `bot:work`;
  - it has room for 8 findings in total;
  - every existing member, read from the meta block and the markers, is compatible with every new finding.

  Candidates come from an issue search. When the search fails or offers no valid target, every issue is listed instead. An issue with `bot:work` is never edited, because its plan was approved against it, so the finding becomes a new issue.
- Dedup by marker: a finding is not filed again while any issue in that repository carries its marker, open or closed. Closing a proposal means "don't do it". Pull requests never count. Markers are checked against GitHub, not the state file, so an empty state file files nothing twice. Fingerprints are per repository. `iwb` first searches the issues for the marker and checks each hit's body for the exact marker. When the search fails or finds no exact match, it lists every issue in the repository once per scan and checks those. When that listing fails too, the finding is skipped this run: the scan logs it, sets `failed_at` and leaves `at` unchanged. A finding is never filed blind.
- `bot:proposed` and intake: intake leaves `bot:proposed` issues, and any issue a worker bot opened, alone until Kenny adds `bot:work`. That holds even if the bot is listed in `trusted_openers`. `bot:proposed` is not a status label, so later status changes keep it.

## Repository layout

| Path | Contents |
| --- | --- |
| `iwb` | The CLI. Standard library only; uses `prbot` for sign-in and tokens. |
| `install-intake.sh` | Installs the launchd job that runs `iwb tick` every 5 minutes. |
| `launchd/` | Proposed plists for event-driven intake (issue queue job, code queue job, hourly backstop) and how to install or roll them back. |
| `bots/` | App specs for `prbot register --spec`, including each App's permissions. |
| `logos/` | Bot logos: SVG sources and 512 px PNGs uploaded to GitHub. |
| `docs/` | [`ci.md`](docs/ci.md) (the check script and workflow), [`event-queue.md`](docs/event-queue.md) (queue-driven intake), [`coding-and-merge.md`](docs/coding-and-merge.md) (plan checks, coding, settings, merge). |
| `docs/assets/` | The README header (SVG source and WebP). |
| `scripts/check.py` | The single check: compile, then run the test suite. |
| `.github/workflows/tests.yml` | Runs `scripts/check.py` on macOS with Python 3.9 and 3.13. |
| `.github/workflows/backup-review.yml` | Backup PR review by the Claude Code GitHub Action when `prbot watch` has not reviewed a head commit for two hours. |
| `tests/` | Unit tests with fake GitHub, models and orchestrator: pick-up, analysis, plan approval, coding and label changes. |
| [`DESIGN.md`](DESIGN.md) | The design: pipeline, model choice, budgets, safety and the OpenClaw bridge. |
| [`AGENTS.md`](AGENTS.md) | Rules for agents and reviewers working in this repository. |

## Security boundaries

- Only issues opened by Kenny or a trusted opener, or labeled `bot:work` by Kenny, are worked on.
- Analysis, approval and scan runs are read-only and use a fresh clone. The clone's own settings and hooks are not loaded (Claude Code `--setting-sources user`, Codex `--disable hooks`). Claude Code also runs with `--tools "Read,Grep,Glob,Agent"` and `--settings '{"disableAllHooks": true}'`, so only those built-in tools exist for it and its subagents and no user or plugin hooks run in the clone. The model CLI gets the same scrubbed environment as coding runs, without GitHub tokens or other secrets.
- Codex read-only runs also use `--ignore-user-config`, `-c web_search="disabled"`, `--disable apps` and `--disable plugins`, because MCP servers, plugins and apps run outside the `-s read-only` sandbox. `--ignore-user-config` skips only the user's file, so before each of these runs `iwb` lists MCP servers from every other configuration layer with `codex mcp list --json`. If any is defined, or the list fails, the run does not start: analysis and approval stop with `bot:blocked` and the reason, and a scan is retried hourly after one OpenClaw notice. These runs need a Codex CLI that knows these flags. An older one fails the run rather than running without them. The reasons are in the "Safety" section of `DESIGN.md`.
- Coding runs only in repositories listed in `coding_repos`, inside orchestrator worktrees of `iwb`'s own clone, never on `main` or a checkout Kenny uses. Its changes are checked against the plan's scope and protected paths before anything is pushed.
- Workers never push to the default branch except through a gated squash merge of a reviewed bot PR (step 5), and never change repository settings, secrets or workflows. In step 4 a policy gate refuses plans that touch `.github/workflows`, secrets, credentials, agent instructions and settings (`AGENTS.md`, `CLAUDE.md`, `.claude/` except the repository's own `.claude/skills`, `.codex/`, `.mcp.json`), git hooks or deploy configuration. No agent can approve them.
- Tokens come from `prbot`: one hour, one repository, never printed or saved. App private keys live in macOS Keychain.
- The backup-review workflow skips pull requests from forks and runs Claude Code in a checkout of the default branch, reading the PR only as diff text, so a PR cannot plant `CLAUDE.md` or `.claude/settings.json` hooks where the workflow's secrets are. Its actions are pinned to commit SHAs.
- The `pr-review-bots` guard hook and `cross-review` skill stop agents from posting or pushing as Kenny.
- This checkout's own Claude Code hook (`.claude/hooks/check_tool.py`) refuses edits to secret-shaped files (`.env*`, `*.pem`, `*.key`, `secrets/`) and Bash commands that would run the live `iwb`, `install-intake.sh` or a launchctl change, and runs the tests after an edit to `iwb` or `tests/`. It is a guard against mistakes, not a sandbox. The matching rules are in `DESIGN.md`.

## Troubleshooting

### An issue is never picked up

Check that Kenny or a trusted opener opened it, or that Kenny added `bot:work`. Issues that were open when intake was installed were marked as seen by `--baseline` and are never picked up; open the issue again as a new one. `./iwb intake --dry-run` shows what the next pass would do. It signs in and reads GitHub, so run it on the machine that has the Keychain keys.

### A comment did not bring the bot back

Only comments from Kenny and trusted openers count. Comments from other bots, including `claude-pr-gh[bot]`, are ignored. Edit the issue's body or post the comment as Kenny.

### The plan is ready but nothing happens

A ready plan waits when `approval_live` is off, when `coding_live` is off, when the repository is missing from `coding_repos`, when the certifications file is missing, when the issue has `bot:stop`, or when `config.json` has `"paused": true`. Comment `status` and the bot's reply names the real state of the issue: which gate is closed, or whether coding is running, stopped or has a PR. Blocked, `bot:stop` and paused issues don't answer commands. The blocked comment explains a block, and removing `bot:blocked` restarts the issue from analysis.

### One agent is out of usage

Nothing to do: the other one covers for it. To set the time by hand, or to take an agent out for another reason, set `agents_off` (see [When one agent is off](#when-one-agent-is-off)). The orchestrator's certifications must include the agent again once it is back: if its certification failed while it was off, coding waits with `codex is not certified` until the next certification run.

### An analysis keeps failing

An outage retries after an hour; at a usage limit the other agent takes over. Two unusable answers mark the issue `bot:blocked`; remove the label to try again. The log is `~/Library/Logs/issue-intake.log`.

## Contributing

Read [AGENTS.md](AGENTS.md) for agent safety and review rules.

Run `python3 scripts/check.py` before opening a PR.

Run the tests before every change and add a regression test for every bug found. Keep `iwb` to the standard library. A behavior change also updates this README and `DESIGN.md`. Agents commit and push with `prbot git <bot> -- commit` and `-- push`, so GitHub attributes the work to a bot rather than to Kenny. Inside an `iwb code` run this rule applies to what is pushed, not to the orchestrator's worktree: `publish` squashes the run into one commit by the worker bot from a trusted copy, so the author of an intermediate worktree commit is not a delivery problem.

## License

MIT, see [LICENSE](LICENSE).
