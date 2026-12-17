<div align="center">

<img src="docs/icon-256.png" width="84" height="84" alt="DSH Subscription Quota Icon" />

# DSH Subscription Quota · 订阅用量

**在 DeepSeek Harness 右侧停靠栏统一查看多家 Coding Plan 订阅额度的轻量插件**

[![DSH Compatibility](https://img.shields.io/badge/DSH-0.2.x_%7C_0.3.x-2563eb?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522.19-339933?style=flat-square)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-Apache--2.0-64748b?style=flat-square)](LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/micookie2/dsh-subscription-quota?style=flat-square&color=0f172a)](https://github.com/micookie2/dsh-subscription-quota/releases)

简体中文 · [English](README.en.md)

[核心特性](#核心特性) · [界面预览](#界面预览) · [支持平台](#支持的供应商) · [快速安装](#安装) · [使用说明](#使用) · [隐私与安全](#隐私与边界) · [本地开发](#开发)

</div>

---

## 核心特性

- **右栏停靠，不中断对话**：作为独立标签页停靠在 DeepSeek Harness（DSH）右侧栏，与主会话并行展示，支持单卡折叠与全局一键折叠。
- **多供应商、多账号聚合**：支持智谱 GLM、MiniMax、Kimi Code、OpenCode Go 与火山方舟，提供供应商筛选条、多维度排序（默认 / 剩余最少 / 剩余最多 / 名称）及「显示剩余量 / 显示用量」全局切换。
- **余量四档配色**：进度条与百分比按剩余比例分级——≥75% 绿、≥50% 蓝、≥25% 橙、低于 25% 红；「显示剩余量 / 显示用量」切换只改读数与条长，颜色始终按剩余量判定，两种视角不会互相矛盾。
- **复用 DSH 凭据体系**：自动发现 DSH 已配置的模型账号并复用其 `apiKeyEnv` 凭据引用（不复制密钥）；手工录入的密钥由 DSH 凭据服务托管，绝不回传浏览器。
- **测试预览与容错快照**：保存前支持「测试获取」只读预检；刷新失败时保留最近一次成功快照并标注过期状态，避免已有读数被清空。

## 界面预览

<div align="center">
  <img src="docs/quota-panel.png" width="380" alt="订阅用量面板：顶部供应商筛选与工具栏，多账号用量卡片" />
  <br />
  <sub>右侧停靠面板：顶部供应商筛选条、设置/折叠/添加/刷新工具栏与多账号额度卡片</sub>
</div>

<br />

<div align="center">
  <img src="docs/card-preview.png" width="540" alt="单张账号卡片：状态指示、获取时间、快速操作、多窗口进度条与重置时间" />
  <br />
  <sub>单卡视图：在线状态指示、套餐标签、多时间窗口进度条与重置倒计时</sub>
</div>

## 支持的供应商

| 供应商 | 鉴权方式 | 取数接口 | 展示指标 |
|---|---|---|---|
| **智谱 GLM Coding Plan** | API Key（国内 `open.bigmodel.cn` / 国际 `api.z.ai`） | `/api/monitor/usage/quota/limit` | 5 小时 / 每周积分或次数窗口（含已用与余量） |
| **MiniMax M Plan** | 订阅 Key（国内 `www.minimax.cn` / 国际 `www.minimax.io`） | `/v1/token_plan/remains` | 按模型池聚合的 5 小时 / 每周百分比（原始计数收于明细） |
| **Kimi Code** | 本机登录态（`~/.kimi-code`、`~/.kimi`）或访问令牌 / `KIMI_TOKEN` | `/coding/v1/usages` | 5 小时、每月及专项额度等多窗口 |
| **OpenCode Go** | API Key（`opencode.ai` 控制台获取） | `opencode.ai/inference/go/v1/usage` | rolling（5h）/ weekly / monthly 窗口与限流状态 |
| **火山方舟 Coding / Agent Plan** | 火山引擎 Access Key（HMAC-SHA256 V4）或本机 `arkcli` 登录态 | `open.volcengineapi.com` / `arkcli usage plan` | 后端百分比（Agent Plan 附带 AFP 绝对值）与刷新时间，支持多产品与团队版 |

> [!TIP]
> Kimi Code 还支持通过环境变量 `KIMI_CODE_HOME` 或 `KIMI_CODE_CREDENTIALS_PATH` 指定凭据路径；火山方舟支持「个人版 / 团队版」及自动发现。

## 安装

运行环境要求：DSH `0.2.1-alpha.3` 及以上（支持 `0.2.x` 与 `0.3.x`，兼容最新的 `0.3.0-rc.2`）。

### 方式一：从 GitHub Releases 安装预构建包（推荐）

从 [GitHub Releases](https://github.com/micookie2/dsh-subscription-quota/releases) 获取对应版本的 `.tgz` 地址后执行：

```sh
dsh plugin --profile web add -w "<release-tgz-url>"
```

### 方式二：从 GitHub 源码仓库安装

```sh
dsh plugin --profile web add github:micookie2/dsh-subscription-quota
```

安装完成后重启 DSH，即可从左侧菜单打开 **订阅用量**（插件自带 `dsh.bundle` 清单，安装命令会自动将其登记到 profile 的 `dsh.profile.bundles`，无需手动启用）。

> [!NOTE]
> - 账号列表保存在 profile 的 `cordis.patch.yml`，密钥保存在 DSH 凭据服务中；卸载插件不会删除已有凭据。
> - 更新插件后若涉及 Remote 方法变更，**需要重启 DSH**（宿主按包名缓存方法表，禁用再启用不会刷新）；仅前端样式或交互改动时刷新页面即可。

## 使用

1. **打开面板**：点击左侧菜单 **订阅用量**，插件会在右侧停靠栏打开标签页，同时保留中间会话区域。
2. **添加或测试账号**：点击右上角 **`+`** 选择供应商并填入凭据（Kimi Code 与火山方舟可直接复用本机登录态）；点击 **测试获取** 可在不写入配置的情况下预览查询结果与卡片效果。
3. **导入 DSH 账号**：面板底部的 **从 DSH 账号导入** 会自动扫描 DSH 已配置的模型路由，直接复用其 `apiKeyEnv` 引用。
4. **单卡管理**：点击卡片右上角编辑按钮可独立开关定时自动刷新、设置刷新间隔（1–1440 分钟，默认 5 分钟）；编辑时密钥留空表示沿用原凭据。
5. **明细与调试**：展开卡片底部 **明细** 可查看各窗口原始数值；表单内 **高级 → 调试** 提供脱敏后的配置引用与最近快照，支持一键复制排查。

## 隐私与边界

- **凭据不出 Host**：密钥仅在 DSH Host 向对应供应商发起查询时读取；浏览器端只接收额度快照与脱敏后的配置状态。
- **不主动刷新 OAuth 令牌**：Kimi Code 的本机登录态过期后需手动重新执行 `kimi login`。
- **纯只读查询**：不触发任何模型推理请求、不消耗模型额度、不建立本地历史数据库、不抓取浏览器控制台 Cookie。

## 开发

本项目采用无构建步骤的原生 ESM 架构，直接运行在 Node.js 与浏览器模块加载器中：

```text
.
├── index.js          # Host 侧 Cordis 服务（账号管理、凭据解析、DSH 路由发现）
├── remote.js         # Typert Remote 接口与严格校验 Schema（Zod）
├── typert.js         # Host TYPERT 声明清单
├── client.js         # 右侧停靠栏与左侧入口 React UI
├── providers/        # 各供应商适配器与火山 V4 签名实现
└── test/             # 单元测试与 UI 交互测试
```

运行测试：

```sh
npm install
npm test
```

新增供应商只需在 `providers/` 下实现取数与标准化逻辑，并在 `providers/index.js` 中注册即可，面板无需改动。

## License

[Apache-2.0](LICENSE) © 2026 micookie2
