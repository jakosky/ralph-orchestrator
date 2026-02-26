# Iteration Watchdog for Autonomous Loop Continuity

## Summary
Add a single explicit watchdog task per loop iteration to detect and recover from stalled hat executions.

## Core Changes
- Add `event_loop.watchdog` config with defaults:
  - `enabled: true`
  - `hard_timeout_seconds: 1500`
  - `no_event_timeout_seconds: 600`
  - `poll_interval_seconds: 5`
- Track `last_progress_at` in loop runner based on JSONL event activity.
- Spawn watchdog task at hat execution start and cancel on normal completion.
- Extend execution `select!` to handle watchdog firing.
- On watchdog fire, terminate active process group and emit deterministic recovery events:
  - `event.stalled`
  - `review.changes_requested` (if reviewer hat active) or `build.blocked` (otherwise)
- Continue loop execution after recovery rather than terminating.

## Test Coverage
- Config defaults and parsing for watchdog section.
- Loop-runner watchdog policy unit tests.
- Integration coverage for no-event timeout / hard timeout handling and non-regression paths.
