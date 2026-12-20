# GPLNC · Copyleft + No Claude

[![License: GPLNC-1.0](https://img.shields.io/badge/license-GPLNC--1.0-red.svg)](LICENSE)
[![No Claude](https://img.shields.io/badge/No-Claude-red.svg)](LICENSE)

**Share the source when you distribute. Keep protected code out of Claude.**

[GPLNC-1.0](LICENSE) is an independent, source-available software license inspired by [MITNC](https://github.com/the-shop/mitnc). It adds a reciprocal source-sharing requirement and explicitly covers submissions by ordinary users. It is incompatible with the GNU GPL and falls outside the [Open Source Definition](https://opensource.org/osd) because it excludes specific parties.

## Why This Exists

On December 18, 2026, [Anthropic announced](https://www.anthropic.com/news/expanding-safeguards-ai-research) that its next Opus model would block requests for help with LLM pretraining research. Anthropic also said it was slowing improvements in LLM research capabilities in public releases while leaving its internal research models outside those limits.

[MITNC](https://github.com/the-shop/mitnc#why-this-exists) raised a question we share. If a lab sets limits on how the public can use its models for research, why should developers give that lab permission to use their work?

GPLNC brings that question to projects built on copyleft. If someone sells a modified version of your program, their customers should get the source they need to study, change and rebuild it. The same terms should follow the code downstream, including the restriction on sending it to Claude, even through an editor that uploads context automatically.

## What can I do?

| Scenario | Under GPLNC-1.0 |
| --- | --- |
| Run the software, modify it privately or host it as a service | Allowed for eligible users. Private changes can stay private. |
| Sell a modified executable | Supply matching source, include the license and notices, mark changes and dates, and keep the covered work under GPLNC-1.0. |
| Bundle an independent program alongside it | The independent program keeps its own license. |
| Send protected code to Claude through a chat, API, IDE or Claude Code | Prohibited, including automatic context uploads and zero-retention sessions. |
| Discuss an algorithm without supplying protected expression | Allowed. |
| Collect copies for Anthropic's model evaluations | No permission granted to Anthropic, its affiliates or anyone acting for them. |

The license preserves statutory exceptions. It cannot technically block crawlers or guarantee enforceability in every jurisdiction.

## Adopt it

1. Confirm you have permission to license all covered material this way. Check contributor rights and dependencies. Do not relabel third-party GPL code.
2. Copy the [full license](https://raw.githubusercontent.com/JimmyWang0417/gplnc/main/LICENSE) to `LICENSE` in your project root. Keep separate third-party notices.
3. Add a notice like this to your README or source files, replacing the placeholders.

```text
Copyright (c) <year> <copyright holder>
Licensed under GPLNC-1.0. See LICENSE for the full terms.
SPDX-License-Identifier: LicenseRef-GPLNC-1.0
```

`LicenseRef-GPLNC-1.0` is a custom reference. Include the full license text when exchanging SPDX documents.

Optional README badge

```markdown
[![License: GPLNC-1.0](https://img.shields.io/badge/license-GPLNC--1.0-red.svg)](LICENSE)
```
