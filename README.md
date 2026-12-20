# ultragi-st

Security automation, compliance tooling, and C/C++ systems engineering.

## Tools

Offline, zero-execution CLIs and GitHub Actions for compliance and security checks:

| Repository | Scope | Inputs | Outputs |
| :--- | :--- | :--- | :--- |
| [`waiverctl`](https://github.com/ultragi-st/waiverctl) | Git-native risk-exception gate with SoD checks, TTL/scope limits, and Ed25519 approvals | SARIF 2.1.0, Prowler OCSF, Cloud Custodian, waiver YAML | OSCAL 1.1.2 (AR + POA&M), DSSEv1, SARIF 2.1.0 |
| [`windowproof`](https://github.com/ultragi-st/windowproof) | SOC 2 Type II observation-window verification and AT-C 205 seeded sampling | Git history, PR/CI exports, `CODEOWNERS` | SHA-256 hash chain, RFC 6962 Merkle proofs, DSSE, OSCAL 1.1.2 AR, SARIF 2.1.0, Markdown |
| [`mcpgov`](https://github.com/ultragi-st/mcpgov) | Cross-client AI least-privilege auditor (9 clients), cryptographic MCP tool-schema lockfile/diff, and zero-daemon stdio parameter firewall | MCP & agent configs (JSON/JSONC/TOML), `tools/list`, instructions, Python/JS/TS source | `mcpgov.lock.json`, hardened client configs, hash-chained `.mcpgov/audit.jsonl`, SARIF 2.1.0, OSCAL 1.1.2 |
| [`privpath`](https://github.com/ultragi-st/privpath) | Offline AWS IAM multi-hop escalation graph and base-vs-head UAR diff | AWS GAAD JSON, Terraform `tfplan.json`, HCL2 `.tf`, Org SCP JSON | Markdown, JSON, CSV, SARIF 2.1.0 |
| [`chainposture`](https://github.com/ultragi-st/chainposture) | Cross-format SBOM/VEX/EPSS delta and GitHub Actions pinning/OIDC posture audit | CycloneDX 1.4-1.6, SPDX 2.3/3.0, OpenVEX/EPSS JSON, workflow YAML | DORA Art. 28 RoI (CSV/JSON), OSCAL 1.1.2 AR, SARIF 2.1.0, Markdown |

## Upstream Contributions

- [`kirklandsig/halo2-decompiled`](https://github.com/kirklandsig/halo2-decompiled) ([16 merged PRs](https://github.com/kirklandsig/halo2-decompiled/pulls?q=is%3Apr+is%3Amerged+author%3Aultragi-st)): byte-matching x86 C/C++ decompilation targeting retail MSVC 7.1 codegen.

## Stack

- Python 3.12 (Pydantic v2, `pytest`, `mypy --strict`, `ruff`), C/C++ (x86/MSVC).
- Formats and standards: SARIF 2.1.0, NIST OSCAL 1.1.2, DSSE / Ed25519, CycloneDX / SPDX / OpenVEX, AWS IAM / Terraform.
