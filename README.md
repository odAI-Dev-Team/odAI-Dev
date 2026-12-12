<p align="center">
  <img src="https://odai-dev-team.github.io/assets/img/icon.png" width="96" alt="odAI">
</p>

<h1 align="center">odAI</h1>

<p align="center">
  <b>Private AI for Mac, iPhone and iPad.</b><br>
  Chat, company knowledge and agents in one native Apple app. Local models first, cloud only when you want it.
</p>

<p align="center">
  <a href="https://odai-dev-team.github.io/en/">Website</a> ·
  <a href="https://odai-dev-team.github.io/en/docs/">Documentation</a> ·
  <a href="../../releases">Download</a>
</p>

<p align="center">English · <a href="README.de.md">Deutsch</a></p>

> **Pre-release.** odAI is not yet in beta. Features and names may still change.

## What odAI does

- **Local models first**: Apple On-Device and open MLX models run right on the Mac, matched to your hardware.
- **Big models, little memory**: expert streaming only loads the parts of a model that are needed. That lets models with around 30 billion parameters run on a Mac with 16 GB at about 10 words per second.
- **Template gallery**: 30 ready-made templates, like in Shortcuts, plus company templates through odAI Node.
- **Cloud with your own key**: Claude (Anthropic) and OpenAI; your key stays in the macOS keychain.
- **Chat for everyday work**: projects, prompt library, model profiles, attachments, dictation, sync via iCloud.
- **Knowledge with sources**: documents and folders as collections (PDF, Office, iWork, Markdown, email, web pages), local semantic search, answers citing file and page.
- **Agents**: with tools (MCP), schedule and budget. Steps that change something only after approval.
- **odAI Node**: turns a Mac into your team's central model router, with auto-routing, categories, teams, budgets, company tokens, youth protection filters and pseudonymization before cloud requests.
- **For business**: deployment via `.pkg` and MDM (e.g. Jamf), preconfiguration via profile.
- **Projects and project tasks**: chats, files, instructions and knowledge per topic. Agents work through tasks as a checklist, and can keep running on the node.
- **Meeting recording**: on-device transcription, minutes as a chat in the project, with a consent reminder.
- **Model workshop** (odAI Pro): adapt local models with your own examples (LoRA via MLX).
- **Cluster**: several Macs share the requests, with a live view. Splitting one model across several Macs is a preview; Thunderbolt 5 is still being tested.

## Variants

| Variant | Description | Distribution |
|---|---|---|
| **odAI Pro** | Mac app with everything, including local MCP servers | `.pkg`, Developer ID, notarized |
| **odAI for iPhone and iPad** | Chats and knowledge on the go | announced with the beta |
| **odAI Node** | Server app and model router for your team | `.pkg`, Developer ID, notarized |

## System requirements

- macOS 27 or later, Mac with Apple silicon
- iOS 27 / iPadOS 27 for the mobile app
- For Apple On-Device: Apple Intelligence turned on
- For larger local models: 32 GB of memory or more recommended

## Installation

1. Download the latest package from [Releases](../../releases) (`odAI-Pro-<version>.pkg` or `odAI-Node-<version>.pkg`).
2. Open the package and follow the installer.
3. Launch odAI and pick a model.

Deploying with MDM and connecting to odAI Node: see the [documentation](https://odai-dev-team.github.io/en/docs/verteilung.html).

## Privacy

- Local models, knowledge index and search run on your device.
- Cloud requests go directly to the provider you choose, with your own key.
- odAI sends no usage data to us.
- odAI Node logs usage without the content of requests and answers.

## Report a bug

Please report bugs and wishes as an [issue](../../issues). Contact: odAIDevTeam@icloud.com

## License

odAI is proprietary software. © 2026 Alexander Wolpert, all rights reserved. Use is governed by the [End User License Agreement (EULA)](https://odai-dev-team.github.io/en/lizenz.html), which is also included in the installer package. Notices for open-source components are in the app under “About odAI”.

---

© 2026 Alexander Wolpert. Apple, Mac, iPhone, iPad, iCloud and Mac Studio are trademarks of Apple Inc. Claude is a trademark of Anthropic, OpenAI a trademark of OpenAI.
