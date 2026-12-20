# ultragi-st

Security tooling, AI agent least-privilege enforcement, and C/C++ systems work.

## Project

- **[`mcpgov`](https://github.com/ultragi-st/mcpgov)** (`v0.5.0`): offline AI agent, Skill & MCP least-privilege firewall — full setup/hardening/wrapping across the 8 major harnesses (Claude Code, VS Code/Copilot, Cursor, Codex, OpenCode, Gemini CLI, Antigravity, OpenClaw), Envelope AEAD Blind Secrets Vault (`mcpgov://secret/<NAME>`), zero-daemon Cross-Server Lethal Trifecta taint breaker, Ed25519-signed audit receipts, Gate 8B runtime prompt-injection guard, and reproducible head-to-head benchmarks (`benchmarks/RESULTS.md`).

## Upstream Contributions

- **[`kirklandsig/halo2-decompiled`](https://github.com/kirklandsig/halo2-decompiled)** ([16 merged PRs](https://github.com/kirklandsig/halo2-decompiled/pulls?q=is%3Apr+is%3Amerged+author%3Aultragi-st)): byte-matching x86 C/C++ decompilation targeting retail MSVC 7.1 codegen.

## Stack

- Python 3.12 (`pydantic`, `pytest`, `mypy --strict`, `ruff`), C/C++ (x86/MSVC).
- Focus: AI/MCP least-privilege security, static analysis, SARIF 2.1.0, and reverse engineering.
