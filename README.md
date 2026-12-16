# ultragi-st

**GRC Engineering · Compliance-as-Code · Systems Engineering**  
`Remote-first · Async`

Building offline-first, tamper-evident compliance automation, cloud/IaC & AI governance tooling, and low-level C/C++ systems software.

---

## Pinned Projects

### GRC Engineering & Compliance-as-Code Suite

| Repository | Focus | Standards & Artifacts |
| :--- | :--- | :--- |
| [`waiverctl`](https://github.com/ultragi-st/waiverctl) | Git-native Exception-as-Code & fail-closed Segregation of Duties (SoD) risk-acceptance gate with drift-resistant SHA-256 fingerprints, TTL/scope-creep caps, and Ed25519 approvals | SARIF 2.1.0, Prowler OCSF, Cloud Custodian, NIST OSCAL 1.1.2 (AR + POA&M), DSSEv1, SOC 2 / ISO 27001 / DORA |
| [`windowproof`](https://github.com/ultragi-st/windowproof) | Offline SOC 2 Type II observation-window verifier reconstructing contiguous branch-protection/CI intervals, full-population commit-to-PR/`CODEOWNERS` joins, and AT-C 205 seeded sampling | SHA-256 Hash Chain, RFC 6962 Merkle Proofs, Ed25519 DSSE, NIST OSCAL 1.1.2 AR, SARIF 2.1.0, CPA Markdown |
| [`mcpgov`](https://github.com/ultragi-st/mcpgov) | Zero-execution static MCP & AI agent governance compiler analyzing configs, instruction files, lockfiles, and Python/TS ASTs for cross-server *Lethal Trifecta* exfiltration paths | SARIF 2.1.0, NIST OSCAL 1.1.2 (AR + Component Def), EU AI Act Annex IV, ISO 42001, NIST AI RMF |
| [`privpath`](https://github.com/ultragi-st/privpath) | Offline multi-hop AWS IAM privilege-escalation graph (GAAD, Terraform `tfplan.json`, HCL2) with explicit `Deny`, permissions-boundary, and multi-SCP evaluation plus deterministic UAR diffs | Multi-Hop BFS Escalation, Toxic Combos, SHA-256 UAR Diffs, SARIF 2.1.0, CSV/JSON/Markdown (SOC 2 / ISO 27001) |
| [`chainposture`](https://github.com/ultragi-st/chainposture) | Offline unified SBOM delta (CycloneDX 1.4–1.6 / SPDX 2.3–3.0 + OpenVEX/EPSS) and GitHub Actions SHA-40 pinning / OIDC blast-radius posture CLI | DORA Art. 28 RoI, NIS2 Art. 21(2)(d), SOC 2 CC9.2, SLSA v1.0, NIST OSCAL 1.1.2 AR, SARIF 2.1.0 |

### Systems & Reverse Engineering

- [`kirklandsig/halo2-decompiled`](https://github.com/kirklandsig/halo2-decompiled) — [16 merged PRs](https://github.com/kirklandsig/halo2-decompiled/pulls?q=is%3Apr+is%3Amerged+author%3Aultragi-st): Byte-matching x86/C++ decompilation and retail MSVC compiler codegen reconstruction.

---

## Upstream Open-Source Contributions (13 PRs)

### Security, Cloud GRC & Supply Chain

| Repository | PR(s) | Scope |
| :--- | :--- | :--- |
| `prowler-cloud/prowler` | [#13839](https://github.com/prowler-cloud/prowler/pull/13839) | Report `MANUAL` instead of silently passing when GCP Cloud Function IAM policy cannot be read |
| `bridgecrewio/checkov` | [#7939](https://github.com/bridgecrewio/checkov/pull/7939) | Handle `azurerm_mysql_flexible_server` public access in Terraform check `CKV_AZURE_53` |
| `cloud-custodian/cloud-custodian` | [#11428](https://github.com/cloud-custodian/cloud-custodian/pull/11428), [#11429](https://github.com/cloud-custodian/cloud-custodian/pull/11429) | GCP Access Approval disabled-API `403` handling; serverless runtime `{now}` policy variable expansion |
| `sigstore/sigstore-python` | [#2020](https://github.com/sigstore/sigstore-python/pull/2020), [#2021](https://github.com/sigstore/sigstore-python/pull/2021) | Fulcio `OtherName` SAN DER `UTF8String` decoding; `OIDCIssuerV2` verification in `Identity` policy |
| `trailofbits/fickling` | [#381](https://github.com/trailofbits/fickling/pull/381) | Support `APPEND` and `APPENDS` opcodes on non-list targets in pickle static analysis |
| `aws-cloudformation/cfn-lint` | [#5176](https://github.com/aws-cloudformation/cfn-lint/pull/5176) | Treat empty arrays as absent in JSON Schema presence keywords |

### Systems, Compilers & Python Ecosystem

| Repository | PR(s) | Scope |
| :--- | :--- | :--- |
| `KhronosGroup/SPIRV-Tools` | [#7091](https://github.com/KhronosGroup/SPIRV-Tools/pull/7091) | Constant-fold `GLSL.std.450` normalized pack/unpack instructions in `spirv-opt` |
| `simdjson/simdjson` | [#3235](https://github.com/simdjson/simdjson/pull/3235) | On-Demand parser hot-path optimization (removing per-element start bookkeeping, outlining cold paths) |
| `c-ares/c-ares` | [#1525](https://github.com/c-ares/c-ares/pull/1525) | Clamp DNS TTLs `> INT_MAX` to `0` per RFC 2181 §8 |
| `marimo-team/marimo` | [#12416](https://github.com/marimo-team/marimo/pull/12416) | Route embedded `anywidget` comm state updates to owning kernel |
| `python-poetry/poetry-core` | [#1029](https://github.com/python-poetry/poetry-core/pull/1029) | Preserve all `[project].authors` and `[project].maintainers` entries in Core Metadata |

---

## Core Technical Focus

- **GRC & Compliance-as-Code:** Exception-as-Code, Continuous Controls Monitoring (CCM), Observation-Window Verification, SARIF 2.1.0, NIST OSCAL 1.1.2 (AR / POA&M / CD), DSSE / Ed25519, RFC 6962 Merkle Ledgers, SOC 2 Type II, ISO 27001, DORA, NIS2, EU AI Act.
- **Cloud, IaC & Supply-Chain Security:** AWS / GCP / Azure IAM & SCP evaluation, Terraform, CloudFormation, Prowler, Checkov, Cloud Custodian, Sigstore/Fulcio, CycloneDX / SPDX / OpenVEX / SLSA, MCP/AI Agent static security.
- **Systems Engineering:** Python 3.12 (Pydantic v2, Hypothesis, mypy, ruff), C/C++, compiler IR & optimization (`SPIRV-Tools`), high-performance parsing (`simdjson`), network protocol compliance (`c-ares`), x86 reverse engineering.
