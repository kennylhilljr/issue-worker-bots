# Event-driven intake (proposed)

This page holds the reference for the queue-driven way to run `iwb`. The default way, one `iwb tick` every five minutes, is described in the [README](../README.md). The queue jobs are a proposal: `install-intake.sh` does not install them. The install and rollback steps are in [`launchd/README.md`](../launchd/README.md).

## How it works

OpenClaw's github-event-router can drop one JSON file per GitHub issue event into `~/.local/state/github-events/iwb/`. `iwb tick --from-queue <folder>` runs intake, analysis and approval for just the issues named there, reading each issue fresh from GitHub. Once a stage holds, defers or fails an issue, the later stages skip it for that run.

The queue job never codes. An issue whose approved plan is ready to code (with `coding_live` set) gets a hand-off file, the same event with `"stage": "code"` and the installed repository's own name, in `~/.local/state/github-events/iwb-code/`. `iwb code --from-queue <folder>` drains that queue under `work.lock`.

An issue that already has a valid coding hand-off waiting in that queue or its `-deferred` folder gets no second one. A hand-off is matched by content: `"kind": "issue"`, `"stage": "code"`, the same repository and issue number. Symlinks, malformed files and unreadable files never count. The run logs `hand-off already pending`.

## Stale plans

Right before any new coding starts, on every path (the code job, the hourly `tick`, a manual `iwb code`) and while holding `work.lock`, `iwb` reads the issue and its trusted comments again. An issue closed in the meantime is not coded.

If the title or body changed, or a trusted comment came after the analysis, the plan is out of date. `iwb` first records `stale_plan` on the issue's state entry, so approval and coding refuse it on every path until a new analysis clears it. Then it sends an event (`"event": "stale-plan"`) back into the issue queue, which analyzes the issue again, and deletes any code-queue hand-off for it.

The `stale_plan` record carries `"notified": false` until that event is written. If writing it fails, the hand-off is deferred instead and the next coding pass sends the event again. A busy `work.lock` keeps the hand-off waiting. `notified` is set under `state.lock` only while the record is still the one written, so an analysis that cleared or replaced it meanwhile is never undone.

## Sweep requests

When the router sees a post from an allowed GitHub app but can't tell which issue it is about, it writes a sweep request into the issue queue. That is a uniquely named file such as `sweep-20261103T150000000Z-3fa9c1.json` with `"kind": "sweep"` and `"repo"` set to one repository or null. A sweep file without a `"repo"` key is rejected, not taken as a sweep of every repository. `iwb` recognizes sweeps by that content, not by the file name.

All sweep files a run finds become one pass, and the run deletes exactly those. A sweep that arrives during the pass waits for the next run. A sweep runs the hourly pass for that repository, or for every repository when `repo` is null, after the run's queued issues. The pass covers intake, analysis, and approval when `approval_live` is set, and shares whatever is left of the run's per-pass limits.

If a limit stops some of the sweep's work, the sweep file stays in the queue untouched and the next run, a minute later, sweeps again. Issues that become ready to code get hand-offs; the sweep never codes. A sweep is deleted once the pass ran, deferred with an attempt when the pass failed or a repository could not be listed, and rejected when it names a repository the bots aren't installed on. A failure of a single issue inside the pass is left to that issue's own retry, as in the hourly `tick`.

## Queue folders

launchd starts each queue job again, at most once a minute, for as long as its folder holds anything. Every run deletes or moves out everything except issues held back by a per-pass limit, and a run's first issue is never held back. Each queue has two folders next to it. The table shows the issue queue; the code queue's are `iwb-code-deferred/` and `iwb-code-rejected/`.

| Folder | What goes there |
| --- | --- |
| `~/.local/state/github-events/iwb/` | New events from the router, and the untouched files of issues that only hit a per-pass limit (`analysis_concurrency` analyses per run, for example). Those are taken first on the next run. |
| `~/.local/state/github-events/iwb-deferred/` | Files of an issue whose step failed, even when the step caught the error itself (a model, post or push failure; the run exits 1), or whose GitHub read failed (exit 0). Each such move adds 1 to an `attempts` field in the file. Issues waiting for capacity, a pause or a delay also go here, without counting an attempt: every queued event and sweep while `"paused": true` is set in `config.json`, another pass holding `work.lock` (only for an issue that has coding to do), no free coding slot (`code_concurrency`, `max_parallel`, or a run already going in the repository), and the hour after a model failure. The hourly `tick` moves them all back into their queue after its scan. |
| `~/.local/state/github-events/iwb-rejected/` | Anything that can never be handled: bad JSON, no valid repo or issue number, a pull request (including an issue event whose number turns out to be a pull request), a repository the bots aren't installed on, files deferred 24 times, and every other entry found in the queue. Those are stray files such as `.DS_Store`, folders (moved whole, contents untouched) and symlinks (the link itself moves; its target is never followed or touched). Nothing reads or clears this folder; look through it and empty it by hand now and then. |

Handled issues' files are deleted. An empty or missing queue folder exits 0 without a log line. A burst of new issues larger than the per-pass limits drains one run at a time, about a minute apart: each run starts with a fresh budget, so its first issue always goes through, and the issues it couldn't reach stay in the queue for the next run. Plain `tick` reads the issue queue folder from `IWB_QUEUE_DIR`, with the path above as the default. The code queue is the folder next to it with `-code` added.

## Which folders `iwb` will touch

A queue folder is only touched if it is the default path, or its parent folder holds a regular file named `.github-events-queue`. The router creates that file in `~/.local/state/github-events/` with every write, and `iwb` creates it when it writes a hand-off. Any other folder, a folder that is a symlink, or a path that is not a folder is refused with exit 2 and left as it is. The same happens when the queue's `-deferred` or `-rejected` folder exists but is a symlink or a file (checked without following links). The hourly requeue skips such a queue with a log line.

## Locks

Both forms of `tick` take `~/.local/state/issue-worker-bots/tick.lock` (non-blocking) for intake, analysis and approval, so the two jobs never run those steps at once. A run that finds the lock held logs a line and exits 0. A queue run then leaves the folder as it is, since the run holding the lock is active, and launchd starts it again a minute later. Coding passes, in the code job and in the hourly `tick`, take `work.lock`, so only one pass at a time chooses what to code. The runs themselves go on in their own processes (see "Parallel runs" in [coding-and-merge.md](coding-and-merge.md)).
