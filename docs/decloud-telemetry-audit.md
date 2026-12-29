# 去云数据外发审查(decloud telemetry audit)

范围:仅审查客户端(桌面 main / renderer / orcad)在**未登录 Orca 云账号**时会把哪些本地数据发到远端服务器。只读代码得出,依据为各文件内注释与常量(标注文件:行)。

---

## 1. 遥测(PostHog)

| 项 | 事实 | 依据 |
|---|---|---|
| 目标服务器 | `https://us.i.posthog.com`(US PostHog 云) | `src/main/telemetry/posthog-transport.ts:95` |
| 传输器 | `posthog-node` SDK,独立懒加载 chunk,flushAt 20 / flushInterval 10s,离线队列 5000,`disableGeoip: true`,fetch `credentials: 'omit'` | `posthog-transport.ts:89-107` |
| 默认开关 | **官方打包构建(stable/rc)默认开启**:全新安装的桌面 profile 迁移即写 `optedIn: true`(`optedIn: resolvedExistedBefore ? null : true`,全新安装 `fileExistedOnLoad=false` → `true`);老用户拿到 `null` = 首启横幅(关闭/忽略=静默 opt-in,见 `persistBannerAcknowledgeWithoutEmitting`,`client.ts:326`);orcad 无桌面 profile 时 `leaveUsageSharingUnset: !desktopProfile`(`orcad-profile-state-startup.ts:90`)→ 保持 unset → `pending_banner` → **不发送**。非官方构建(本地/贡献者构建,无 `ORCA_BUILD_IDENTITY`/`ORCA_POSTHOG_WRITE_KEY`)**fail closed,永不发送** | `telemetry/client.ts:53-63,105`、`persistence/loading-store/profile-loading/loaded-cohort-migrations.ts:323`、`telemetry/consent.ts:85-105` |
| 采集内容 | 每条事件公共属性(`commonPropsSchema`,`shared/telemetry/telemetry-event-classification.ts:107`):`app_version`、`platform`、`arch`、`os_release`、`install_id`(随机 UUID,首次迁移生成后持久化,`telemetry/install-id.ts`)、`session_id`、`orca_channel`(stable/rc),加实验分组(`experiment-cohort-props`)与每事件业务属性(agent 用量、bot 结果、CPU、浏览器扩展、终端输入时间计数等,均为**元数据/计数**,非文件内容、非聊天内容) | `telemetry/posthog-transport.ts:13-26`、`ipc/telemetry.ts:21-92`(main-owned 事件表) |
| 鉴别信息 | distinct_id = 匿名 `install_id`;无邮箱/账号;IP 富化被禁用 | `client.ts:115-121` |
| consent 机制 | `resolveConsent`(`telemetry/consent.ts:85`)优先级:托管策略/团队策略禁用 → `DO_NOT_TRACK` / `ORCA_TELEMETRY_DISABLED` 环境变量 → CI 环境变量 → 设置 `settings.telemetry.optedIn`;`track()` 出口强制 `consent.effective === 'enabled'`(`client.ts:238` 附近),`pending_banner`/`disabled` 均不发送 | `consent.ts`、`client.ts` |
| UI 入口 | 设置 → Privacy(`PrivacyPane.tsx`,经 `telemetry:setOptIn` IPC);首启横幅 `FirstLaunchBanner`(仅老用户);隐私政策 `https://orca.dev/docs/telemetry`(`renderer/src/diagnostics/telemetry/telemetry.ts:12`) | |
| 渲染进程 | 不打包 SDK;`telemetryTrack` IPC 由 main 校验 schema 后统一发送(防伪造,`ipc/telemetry.ts:2`、`diagnostics/telemetry/telemetry.ts:1-3`) | |

**结论:未登录时遥测独立于云账号;官方构建全新安装默认开启。** fork 去云最干净的做法是把 `client.ts:53` 的 `TELEMETRY_ENABLED` 编译常量改为 `false`(构建期常量,`config/scripts/desktop-build/telemetry-contracts/verify-telemetry-constants.mjs` 按固定形状 grep),一行回退。

## 2. 应用自动更新(src/main/updater/)

| 项 | 事实 |
|---|---|
| 服务器 | GitHub:release feed `https://github.com/stablyai/orca/releases.atom`(`releases/updater-release-feed-fetch.ts:7`)、清单/包 `https://github.com/stablyai/orca/releases/download/<tag>/latest-mac.yml|latest-linux*.yml`(`releases/updater-release-readiness.ts:22`)、API `api.github.com/repos/*/releases`(`releases/updater-release-builds.ts:31`);electron-updater generic provider 指向同一 GitHub 下载基址(`updater/updater-generic-feed-options.ts`) |
| 附加端点 | `https://orca.dev/whats-new/changelog.json`(更新说明,`releases/updater-changelog.ts:31`)、`https://orca.dev/whats-new/nudge.json`(营销/公告 + rollout kill-switch 配置,纯下载,`updater/nudges/nudge-campaign.ts:13`、`updater/rollout/rollout-flags.ts:240`) |
| 携带数据 | 纯 GET,无账号、无 install_id、无自定义查询参数;暴露的是 IP 与客户端默认 User-Agent |
| 频率 | 自动检查 24h 一次(`updater-events.ts:23 AUTO_UPDATE_CHECK_INTERVAL_MS = 24h`) |
| 关闭方式 | 设置里更新模式可关(团队策略只在登录+受管时覆盖,`shared/orca-profiles/orca-cloud-team-policy.ts`);未登录时完全由本地设置决定 |
| fork 注意 | fork 后这些地址仍指向上游 `stablyai/orca` 与 `orca.dev`。作为 fork 应改为自己的 release 仓或直接禁用;这是去云改造的顺手项 |

## 3. agent CLI 更新检查(shared/updater/agent-cli-update-mode.ts、src/main/agent-cli-update/)

| 项 | 事实 |
|---|---|
| 服务器 | `registry.npmjs.org`(npm 包,`agent-cli-latest-release.ts:125`)、`formulae.brew.sh`(brew,`:133,138`)、`api.github.com/repos/*/releases/latest`(`:143`)、`https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json`(`:54`)、antigravity manifest `*.run.app`(`:56`)、grok `storage.googleapis.com/grok-build-public-artifacts`(`grok-unified-release.ts:17`) |
| 携带数据 | 纯版本查询 GET,无用户标识;失败有界退避(`agent-cli-cached-lookup.ts`) |
| 策略 | 未登录 `agentCliPolicy` 返回 `'member'` → 完全由用户设置(`checkAgentCliUpdates` / `agentCliUpdateMode`,`shared/updater/agent-cli-update-mode.ts:13-77`);可在设置中关 |

## 4. 向 orca-cloud 的设备/客户端上报(desktop-client-report.ts)

- `collectAuthorizedDesktopReport`(`cloud-auth/desktop-client-report.ts:50`):仅当会话 capabilities 含 `desktop.deviceReporting` 且 org 在 `reportingOrgIds` 内才生成报告头(`v=…;os=…;ch=…;upd=…;label=<hostname>;mdm=1`),作为 HTTP 头 POST 到 `capabilitiesEndpoint`(`cloud-auth/profile-cloud-client.ts:262-273`)。
- **触发前提是已登录且团队策略开启**:能力刷新(`profile-cloud-capability-refresh.ts:80`)发生在云会话存在之后;`refreshCurrentOrcaProfileAuth` 对未登录 profile 直接返回 `{status:'local'}`,不产生任何请求。
- **未登录:零上报。** `hostname`(主机名截断 256 字符)只在登录+受管场景随头外发。

## 5. 外部域名对照表(域名 → 触发条件 → 携带数据)

### Orca 自营域名

| 域名 | 触发条件 | 携带数据 |
|---|---|---|
| `login.onorca.dev` | 仅用户发起登录/刷新会话/能力刷新 | 授权码/PKCE、refresh token、machineId(随机 UUID,`runtime/hosts/platform-probe/host-descriptor.ts:87`) |
| `connector.orca.dev` | 仅登录 + 连接器云连接(hello/poll/acks/replies) | bot 清单、自动化触发规则、Slack/Linear/GitHub 事件回包(见 `cloud/packages/connector-contract`) |
| `relay.onorca.dev` | 仅登录(移动端经云 relay 配对) | relay token、host 身份(X25519 公钥)、手机帧 splice |
| `push.onorca.dev` | 用户配对手机并注册推送(不强依赖登录,host-key 认证,`runtime/push/desktop-push-service.ts:1`) | 手机 push token 摘要、通知载荷(APNs/FCM 经网关) |
| `share.onorca.dev` | 仅登录 + 发布/分享 artifact | artifact 内容 |
| `console.orca.dev` | 仅登录 + 用户点"打开控制台" | 一次性 ticket |
| `oidc.orca.dev` | 常量定义,当前仅测试引用(`shared/project/cloud/project-cloud-oidc-contract.ts`),无运行时调用 | — |
| `www.onorca.dev` | 常量(创建 Google OAuth 同意屏时填的官网/隐私链接文案,`shared/google/google-console-setup.ts:17-18`),非请求目标 | — |
| `orca.dev` | changelog / nudge / 隐私政策 URL(见上) | 纯 GET |

### 第三方(与"去云"无关,但按"所有外发"列出)

| 域名 | 触发条件 | 携带数据 |
|---|---|---|
| `us.i.posthog.com` | 遥测 consent enabled(官方构建默认开) | 匿名使用遥测(见 §1) |
| `github.com` / `api.github.com` | ①更新检查(自动);②用户配置 gh CLI 后的 star 检查(`star-nag/agent-value-moment.ts` → `github/client/fetch/orca-star.ts`,查询用户是否 star 过 `stablyai/orca`,用**用户自己的 gh 凭据**);③用户配置的 GitHub 连接器/repo 操作 | 版本查询 / 用户 gh 身份下的只读查询 |
| `registry.npmjs.org`、`formulae.brew.sh`、`cdn.agentclientprotocol.com` 等 | agent CLI 更新检查(见 §3) | 版本查询 |
| `nodejs.org` / `unofficial-builds.nodejs.org` / `huggingface.co` / `storage.googleapis.com` / `qwen-code-assets.oss-cn-hangzhou.aliyuncs.com` | 运行时/模型/CLI 资产下载(用户安装 agent、语音模型时) | 纯下载 |
| `api.openai.com`、`api.anthropic.com`、`chatgpt.com/backend-api`(用量)、`*googleapis.com`、`api.groq.com`、`z.ai`、`x.ai`、`open.bigmodel.cn`、`mimo.xiaomi.com`、`code.kimi.com`、`qoder.com.cn`、`hermes-agent.nousresearch.com` 等 | 用户自行配置/登录的 AI provider(本地凭据) | 用户自己的 API 调用 |
| `backend.composio.dev` | 用户给 bot 接 Composio 工具并填 API key(`composio/composio-api.ts:31`) | 工具连接请求 |
| `open.feishu.cn` / `open.larksuite.com`、`api.telegram.org`(经 Bot API)、t.me | 用户连接 Feishu/Lark、Telegram 连接器(本地连接器,直连) | 消息收发 |
| `accounts.google.com` / `oauth2.googleapis.com` | 用户连接 Google 工具 | OAuth |
| `slack.com` / `linear.app` / `discord.com` | 用户连接的第三方工具/链接(云连接器在登录后经 orca 云;本地直连仅 CLI 动作) | — |
| `mcp.*`(zapier/notion/stripe/…) | 用户配置的 MCP 服务器 | 用户操作 |
| `kagi.com`、`duckduckgo.com`、`bing.com`、`google.com` | 用户在浏览器/搜索里主动发起 | 浏览行为 |
| 任意 URL link-preview(`link-preview/`) | 用户打开/悬停链接 | 目标 URL GET |

**明确不外发**:崩溃转储(`crash-reporting/capture/crashpad-capture.ts:48` `uploadToServer: false`,无 submitURL);诊断包仅用户在 Privacy 面板主动上传且走 ticket(官方构建注入 `ORCA_DIAGNOSTICS_TOKEN_URL`,`observability/diagnostic-upload-endpoint.ts`);本地 usage 统计(`src/main/usage/`)不出机器。

## 6. 结论:未登录时的默认网络外发与处置建议

**默认发生的外发(未登录)**:

1. **PostHog 遥测** —— 官方构建全新安装默认开启;可设置里一键关,或 `DO_NOT_TRACK=1`。**去云改造应顺手处理:置 `TELEMETRY_ENABLED = false`(`client.ts:53`)或构建时不注入 WRITE_KEY(非官方构建已 fail closed)。**
2. **应用更新检查**(GitHub releases + orca.dev changelog/nudge)—— 24h 一次,无标识数据;设置可关。**fork 需改指自有 release 源或禁用。**
3. **agent CLI 更新检查**(npm/brew/GitHub 等公共 registry)—— 默认跟随用户设置;可关。
4. 用户主动配置的功能(直连 Telegram/Lark、Google、AI provider、gh CLI star 检查、手机推送)—— 由用户行为触发,不属于"静默外发"。

**登录后才存在的外发**:login/connector/relay/share/console/push-onorca 全部或要求云会话,或要求用户显式配对/发布;未登录为静默(零请求)。

**去云改造顺手项优先级**:
1. 遥测默认关/编译移除(一行常量);
2. 更新源指向 fork(或保持但知晓其指向上游 `stablyai/orca`);
3. `orca.dev` 的 changelog/nudge 拉取随更新源一起处理(其中 nudge 还会下发 rollout kill-switch 配置,注意这是上游可远程影响 fork 行为的通道);
4. 其余 orca-cloud 调用在未登录下已天然静默,配合 A4 路线 1(configured: false)后全部不可达。
