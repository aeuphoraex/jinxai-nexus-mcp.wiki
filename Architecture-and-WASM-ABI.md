# Architecture & Plain C-ABI WebAssembly Bridge

JINXAI NEXUS is built from a single Rust workspace (`nexus-core`, `nexus-host`, `nexus-wasm`) with **zero Python runtime**, **zero pip virtualenvs**, and **zero local CUDA driver dependencies**.

## 1. Shared `nexus-core` Crate
`nexus-core` contains pure-Rust deterministic math and data contracts with zero OS syscalls. Compiling the exact same crate into both the native host (`axum` + `tokio`) and the browser WebAssembly module guarantees identical outputs across server APIs and browser execution.

## 2. Plain C-ABI `wasm32-unknown-unknown` Bridge (~200 KB)
Instead of dragging in heavy JavaScript binding frameworks, `nexus-wasm` exports a minimal linear-memory C ABI (~200 KB release binary):
- `nexus_alloc(len) -> *mut u8` / `nexus_free(ptr, len)` — Explicit caller-managed linear memory buffers.
- `nexus_version_ptr() -> *const c_char` — NUL-terminated runtime version.
- `rf_analyze(ptr, len, xptr, xlen)` — Deterministic spectral & matrix snapshot computation.
- `ternary_compress_json(ptr, len)` — Deterministic 2-bit ternary block codec.
- `ledger_stats_json(ptr, len)` — Brier score and calibration statistics over prediction cards.

## 3. Core Subsystems
- **Quasar Codec (`quasar-codec`):** Encodes floating-point vectors/matrices into 2-bit ternary sign codes (`{-1, 0, 1}`) with per-group least-squares scale factors.
- **Scope Atlas (`atlas-scanner`):** Read-time taxonomy classifier spanning **22 scopes** and **136 classifications** with deterministic scoring.
- **Nova Ledger (`nova-ledger`):** Append-only JSONL ledger scoring operational predictions with Brier calibration (`(p - outcome)^2`).
- **Observatory WebOS:** Responsive desktop shell housing 10 integrated applications (Control Deck, RF Lab, Sentinel Core, Scope Atlas, MCP Bridge, Quasar Codec, Nova Ledger, Atlas Scanner, Event Log, Settings).

Return to [[Home]] or explore [[MCP 2.0 Gateway & x402|MCP-2.0-Gateway-and-x402]].