# ultragi-st

**GRC Engineering · Security Automation · Systems Engineering**  
`Remote-first · Async`

Building verifiable compliance automation, cloud/IaC security controls, and low-level C/C++ systems software.

---

## Flagship Project

### [`waiverctl`](https://github.com/ultragi-st/waiverctl) — Git-Native Exception-as-Code

Policy-driven risk exception and audit-evidence workflow engineered for CI/CD and continuous compliance:

- **SoD-Verified Governance:** Enforces Segregation of Duties (requester ≠ approver) directly in Git workflows with time-bounded expirations and tamper-evident review trails.
- **SARIF 2.1.0 Integration:** Ingests scanner findings and generates structured, auditable suppressions without silently masking unapproved risk.
- **Framework & OSCAL Alignment:** Maps exceptions and compensating controls to **SOC 2**, **ISO 27001**, and **DORA**, exporting machine-readable **NIST OSCAL 1.1.2 POA&M** artifacts.

---

## Upstream Open Source Contributions

### Security, Cloud GRC & Supply Chain

| Repository | PR(s) | Scope |
| :--- | :--- | :--- |
| `prowler-cloud/prowler` | [#13839](https://github.com/prowler-cloud/prowler/pull/13839) | Report `MANUAL` when GCP Cloud Function IAM policy cannot be read |
| `bridgecrewio/checkov` | [#7939](https://github.com/bridgecrewio/checkov/pull/7939) | Handle `azurerm_mysql_flexible_server` public access in Terraform check `CKV_AZURE_53` |
| `cloud-custodian/cloud-custodian` | [#11428](https://github.com/cloud-custodian/cloud-custodian/pull/11428), [#11429](https://github.com/cloud-custodian/cloud-custodian/pull/11429) | GCP Access Approval disabled-API `403` handling; serverless runtime `{now}` policy variable expansion |
| `sigstore/sigstore-python` | [#2020](https://github.com/sigstore/sigstore-python/pull/2020), [#2021](https://github.com/sigstore/sigstore-python/pull/2021) | Fulcio `OtherName` SAN DER `UTF8String` decoding; `OIDCIssuerV2` verification in `Identity` policy |
| `trailofbits/fickling` | [#381](https://github.com/trailofbits/fickling/pull/381) | Support `APPEND` and `APPENDS` opcodes on non-list targets in pickle static analysis |
| `aws-cloudformation/cfn-lint` | [#5176](https://github.com/aws-cloudformation/cfn-lint/pull/5176) | Treat empty arrays as absent in JSON Schema presence keywords |

### Systems, Compilers & Low-Level C/C++

| Repository | PR(s) | Scope |
| :--- | :--- | :--- |
| `KhronosGroup/SPIRV-Tools` | [#7091](https://github.com/KhronosGroup/SPIRV-Tools/pull/7091) | Constant-fold `GLSL.std.450` normalized pack/unpack instructions in `spirv-opt` |
| `simdjson/simdjson` | [#3235](https://github.com/simdjson/simdjson/pull/3235) | On-Demand parser hot-path optimization (removing per-element start bookkeeping, outlining cold paths) |
| `c-ares/c-ares` | [#1525](https://github.com/c-ares/c-ares/pull/1525) | Clamp DNS TTLs `> INT_MAX` to `0` per RFC 2181 §8 |
| `kirklandsig/halo2-decompiled` | [16 merged PRs](https://github.com/kirklandsig/halo2-decompiled/pulls?q=is%3Apr+is%3Amerged+author%3Aultragi-st) | Byte-matching x86/C++ decompilation and compiler codegen reconstruction |

---

## Core Technical Focus

- **GRC & Security Automation:** Exception-as-Code, Continuous Controls Monitoring (CCM), SARIF 2.1.0, NIST OSCAL 1.1.2, SOC 2, ISO 27001, DORA, Sigstore/Fulcio verification.
- **Cloud & IaC Policy:** AWS, GCP, Azure, Terraform, CloudFormation, Cloud Custodian, Checkov, Prowler.
- **Systems Engineering:** Python, C/C++, compiler IR & optimization (`SPIRV-Tools`), high-performance parsing (`simdjson`), network protocol compliance (`c-ares`), x86 reverse engineering.
