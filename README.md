**I turn security and compliance requirements into checks that run as code and leave evidence an auditor can verify.**

### [mcpgov](https://github.com/ultragi-st/mcpgov): least privilege for AI agents

AI coding agents read files, run commands and call outside services. mcpgov sits in between: you write the policy, it allows or blocks each call, keeps credentials away from the model, and writes a hash-chained log with signed receipts.

Four of the eight cases that `mcpgov demo` replays:

| The agent tries to | Decision |
|---|---|
| Read `../../.env`, outside its project | Blocked |
| Run a `DELETE` hidden inside a read-only query | Blocked |
| Use a stored token in a database query | Allowed, and the token is removed from the reply |
| Send private data to an outside address | Blocked |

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
