# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

chunk-byte-cap-utf8

## Roadmap

### context-sandboxing-engine — Context Sandboxing and Chunked Retrieval Engine

Status: done

Acceptance:
- Captures and sandboxes tool output exceeding size threshold into SQLite storage
- Generates deterministic structural summary preview with line and byte counts
- Indexes chunks with hard chunk-size limits to prevent database bloat
- Provides targeted search and retrieval within sandboxed outputs without polluting active model context

Implementation: `backend/app/services/sandbox_service.py`, `backend/app/api/endpoints.py`, `backend/app/core/database.py`

Tests: `backend/tests/test_sandbox.py`

### metrics-accounting — Anti-Contradiction Context Savings Accounting

Status: done

Acceptance:
- Enforces mathematical invariants so session savings never exceed global totals
- Calculates true savings percentage strictly from diverted output
- Reports zero savings when no tool execution was diverted

Implementation: `backend/app/services/metrics_service.py`, `backend/app/api/endpoints.py`

Tests: `backend/tests/test_metrics.py`

### safe-platform-routing — Safe Cross-Platform MCP Routing and Framing

Status: done

Acceptance:
- Provides benign tool guidance framing across 17 IDE platforms
- Eliminates prompt-injection false positives in auto-mode classifiers
- Supports OpenCode v2 configuration and platform-specific exports

Implementation: `backend/app/services/routing_service.py`, `backend/app/api/endpoints.py`

Tests: `backend/tests/test_routing.py`

### bounded-executor — Watchdog-Enforced Bounded Execution Runner

Status: done

Acceptance:
- Enforces wall-clock timeout bounding across command execution, indexing, and search
- Supports abort signals to interrupt in-flight execution on user request
- Reaps orphan child processes on parent termination

Implementation: `backend/app/services/executor_service.py`

Tests: `backend/tests/test_executor.py`

### chunk-byte-cap-utf8 — UTF-8 Safe Byte-Bounded Chunk Slicing

Status: done

Acceptance:
- Oversized single-line payloads are sliced on UTF-8 byte boundaries so every chunk stays strictly within max_chunk_size bytes
- Multibyte text no longer produces chunks exceeding the byte cap (hard chunk-size invariant preserved)
- Reassembled chunks reproduce the original payload with no data loss

Implementation: `backend/app/services/sandbox_service.py`

Tests: `backend/tests/test_sandbox.py`

