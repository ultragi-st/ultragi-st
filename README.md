# ultragi-st

Security tooling, AI agent least-privilege enforcement, and C/C++ systems work.

## Project

- **[`mcpgov`](https://github.com/ultragi-st/mcpgov)** (`v0.2.0`): offline least-privilege auditor across 9 AI coding clients (Claude Code, Cursor, VS Code, Codex, OpenCode, Gemini CLI, Cline, Roo, Windsurf), cryptographic MCP tool-schema lockfile & semantic diff (`lock` / `diff`), and zero-daemon JSON-RPC stdio firewall (`wrap`).

## Upstream Contributions

- **[`kirklandsig/halo2-decompiled`](https://github.com/kirklandsig/halo2-decompiled)** ([16 merged PRs](https://github.com/kirklandsig/halo2-decompiled/pulls?q=is%3Apr+is%3Amerged+author%3Aultragi-st)): byte-matching x86 C/C++ decompilation targeting retail MSVC 7.1 codegen.

## Stack

- Python 3.12 (`pydantic`, `pytest`, `mypy --strict`, `ruff`), C/C++ (x86/MSVC).
- Focus: AI/MCP least-privilege security, static analysis, SARIF 2.1.0, and reverse engineering.
