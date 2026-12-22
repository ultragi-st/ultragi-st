**I turn security and compliance requirements into checks that run as code and leave evidence an auditor can verify.**

### [mcpgov](https://github.com/ultragi-st/mcpgov): least privilege for AI agents

AI coding agents read files, run commands and call outside services. mcpgov sits in between: you write the policy, it allows or blocks each call, keeps credentials away from the model, and writes a log that shows later edits.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ultragi-st/ultragi-st/main/assets/log-dark.svg">
  <img alt="Five consecutive log entries, each linked to the one above. Use a token from a tool never granted it: blocked. Use it in the query it was granted for: allowed. The reply to that query repeats the token: removed. Read ../../.env, outside the project: blocked. Run a DELETE hidden in a read-only query: blocked." src="https://raw.githubusercontent.com/ultragi-st/ultragi-st/main/assets/log-light.svg" width="560">
</picture>

Entries 2 to 6 of the log that `mcpgov demo` writes. Each one stores the hash of the one above, so an edit to an old entry breaks the chain from there on.

The mcpgov [control mapping](https://github.com/ultragi-st/mcpgov/blob/main/docs/control-mapping.md) covers SOC 2, ISO/IEC 27001, ISO/IEC 42001, the EU AI Act, NIST AI RMF and NIST SP 800-53, and names the gaps. You can read an [example report](https://github.com/ultragi-st/mcpgov/blob/main/docs/example-annex-iv.md) without installing anything.

### Fixes proposed to cloud compliance tools

| Project | What changes | Status |
|---|---|---|
| [Prowler](https://github.com/prowler-cloud/prowler/pull/13839) | A Cloud Function check reports `MANUAL` when it cannot read the access policy, instead of `PASS`. | ![Pull request status](https://img.shields.io/github/pulls/detail/state/prowler-cloud/prowler/13839?label=) |
| [Checkov](https://github.com/bridgecrewio/checkov/pull/7939) | `CKV_AZURE_53` stops raising false positives on MySQL flexible servers. | ![Pull request status](https://img.shields.io/github/pulls/detail/state/bridgecrewio/checkov/7939?label=) |
| [Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian/pull/11428) | A project with the Access Approval API turned off no longer aborts the filter. | ![Pull request status](https://img.shields.io/github/pulls/detail/state/cloud-custodian/cloud-custodian/11428?label=) |
| [Cloud Custodian](https://github.com/cloud-custodian/cloud-custodian/pull/11429) | `{now}` is resolved each time a serverless policy runs. | ![Pull request status](https://img.shields.io/github/pulls/detail/state/cloud-custodian/cloud-custodian/11429?label=) |
| [cfn-lint](https://github.com/aws-cloudformation/cfn-lint/pull/5176) | Empty lists count as absent in rules about which properties go together. | ![Pull request status](https://img.shields.io/github/pulls/detail/state/aws-cloudformation/cfn-lint/5176?label=) |

### Elsewhere

[16 merged pull requests](https://github.com/kirklandsig/halo2-decompiled/pulls?q=is%3Apr+is%3Amerged+author%3Aultragi-st) to halo2-decompiled, rebuilding C and C++ from x86 machine code. Other fixes sent to [SPIRV-Tools](https://github.com/KhronosGroup/SPIRV-Tools/pull/7091), [fickling](https://github.com/trailofbits/fickling/pull/381) and [poetry-core](https://github.com/python-poetry/poetry-core/pull/1029).

For work or questions, [open an issue](https://github.com/ultragi-st/ultragi-st/issues/new).
