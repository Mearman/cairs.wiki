# 8. PIR - Parallel Intermediate Representation

## 8.1 Purpose
Extends EIR with parallel and asynchronous execution: spawn tasks, await results, communicate over channels, and race/select across futures.

## 8.2 Relationship to EIR
Strict superset of EIR; preserves EIR semantics; does not alter EIR meaning.

## 8.3 Extensions
- `par` — parallel composition of branches
- `spawn` — start async task returning a Future
- `await` — wait for a Future (with optional timeout/fallback)
- `channel(type, size)` — create buffered channel
- `send` / `recv` — channel operations
- `select` — wait for first-completing future (optional timeout/fallback)
- `race` — parallel tasks returning all results

## 8.4 Timeout/fallback semantics
Timeouts on `await`/`select` provide guaranteed completion; optional `returnIndex` to report which branch fired (or timeout).

## 8.5 Evaluation context
Reuses EIR state and adds async state (taskId, scheduler, channels, taskPool, parentTaskId).