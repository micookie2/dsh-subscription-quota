<div align="center">

<img src="docs/icon-256.png" width="84" height="84" alt="DSH Subscription Quota Icon" />

# DSH Subscription Quota

**A docked right-sidebar dashboard for monitoring Coding Plan quotas inside DeepSeek Harness**

[![DSH Compatibility](https://img.shields.io/badge/DSH-0.2.x_%7C_0.3.x-2563eb?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522.19-339933?style=flat-square)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-Apache--2.0-64748b?style=flat-square)](LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/micookie2/dsh-subscription-quota?style=flat-square&color=0f172a)](https://github.com/micookie2/dsh-subscription-quota/releases)

[简体中文](README.md) · English

[Features](#features) · [Screenshots](#screenshots) · [Providers](#supported-providers) · [Installation](#installation) · [Usage](#usage) · [Privacy](#privacy--boundaries) · [Development](#development)

</div>

---

## Features

- **Non-intrusive Right Sidebar**: Docks neatly alongside the active conversation in DeepSeek Harness (DSH), with per-card and global collapse controls.
- **Multi-Provider & Multi-Account**: Aggregates Zhipu GLM, MiniMax, Kimi Code, OpenCode Go, and Volcengine Ark with provider filter tabs, flexible sorting (default, lowest remaining, highest remaining, name), and a global Remaining / Consumed toggle.
- **Four-Tier Headroom Colors**: Progress bars and percentages are graded by remaining share — ≥75% green, ≥50% blue, ≥25% orange, below 25% red. The Remaining / Consumed toggle only flips the reading and the bar length; the color always follows the remaining share, so the two views never contradict each other.
- **DSH Credential Reuse**: Discovers existing DSH model routes and reuses their `apiKeyEnv` references without copying secrets; manually entered keys are stored in the DSH credential service and never sent back to the browser.
- **Dry-Run Testing & Stale Fallback**: Test credentials with a read-only preview before saving; failed refreshes preserve the last valid snapshot with a stale indicator.

## Screenshots

<div align="center">
  <img src="docs/quota-panel.png" width="380" alt="Subscription quota panel with provider filters, toolbar, and account cards" />
  <br />
  <sub>Right-sidebar panel: provider filter strip, settings/collapse/add/refresh toolbar, and multi-account quota cards</sub>
</div>

<br />

<div align="center">
  <img src="docs/card-preview.png" width="540" alt="Single account card showing status indicator, plan badge, progress bars, and reset times" />
  <br />
  <sub>Account card: status dot, plan tag, multi-window progress bars, and reset countdowns</sub>
</div>

## Supported Providers

| Provider | Authentication | Endpoint / CLI | Metrics |
|---|---|---|---|
| **Zhipu GLM Coding Plan** | API Key (`open.bigmodel.cn` / `api.z.ai`) | `/api/monitor/usage/quota/limit` | 5-hour / weekly credit or request windows |
| **MiniMax M Plan** | Subscription Key (`www.minimax.cn` / `www.minimax.io`) | `/v1/token_plan/remains` | Model-pool 5-hour / weekly percentages (raw counts in details) |
| **Kimi Code** | Local CLI session (`~/.kimi-code`, `~/.kimi`) or access token / `KIMI_TOKEN` | `/coding/v1/usages` | 5-hour, monthly, and dedicated quota windows |
| **OpenCode Go** | API Key (from `opencode.ai` console) | `opencode.ai/inference/go/v1/usage` | Rolling (5h), weekly, and monthly windows with limit status |
| **Volcengine Ark Coding / Agent Plan** | Access Key (HMAC-SHA256 V4) or local `arkcli` session | `open.volcengineapi.com` / `arkcli usage plan` | Backend percentages (plus AFP figures for Agent Plan), personal & team plans |

## Installation

Requires DSH `0.2.1-alpha.3` or later (supports `0.2.x` and `0.3.x`, including `0.3.0-rc.2`).

### From GitHub Releases (Recommended)

Download or pass the `.tgz` URL from [GitHub Releases](https://github.com/micookie2/dsh-subscription-quota/releases):

```sh
dsh plugin --profile web add -w "<release-tgz-url>"
```

### From GitHub Source

```sh
dsh plugin --profile web add github:micookie2/dsh-subscription-quota
```

Restart DSH after installation and open **订阅用量** from the left menu. The plugin ships a `dsh.bundle` manifest, so DSH registers it into `dsh.profile.bundles` automatically.

> [!NOTE]
> - Account metadata is stored in the profile's `cordis.patch.yml`, while secrets reside in the DSH credential service (uninstalling the plugin preserves credentials).
> - Updating the plugin with new or modified Remote methods requires **restarting DSH**; UI-only updates only require a browser refresh.

## Usage

1. Open **订阅用量** from the left sidebar to launch the docked panel without leaving your conversation.
2. Click **`+`** to add an account (or reuse local sessions for Kimi Code / Volcengine), and use **测试获取** to preview the fetched quota before saving.
3. Use **从 DSH 账号导入** to link existing DSH model credentials by reference.
4. Edit any card to configure per-account auto-refresh (1–1440 minutes, default 5 minutes); leave the secret input blank to keep the stored credential.
5. Expand **明细** on a card for raw window numbers, or open **高级 → 调试** in the form for redacted configuration & snapshot diagnostics.

## Privacy & Boundaries

- **Host-only Secrets**: Credentials are resolved exclusively on the DSH Host when querying provider APIs; the browser receives only quota snapshots and masked states.
- **No Token Refresh**: Expired Kimi Code local sessions must be renewed via `kimi login`.
- **Strictly Read-Only**: Never consumes model inference quota, stores historical databases, or scrapes browser cookies.

## Development

Zero-build ESM codebase running directly on Node.js and DSH's client module loader:

```sh
npm install
npm test
```

## License

[Apache-2.0](LICENSE) © 2026 micookie2
