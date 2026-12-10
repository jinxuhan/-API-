# 谷歌反重力（Google Antigravity）API 地域限制问题 —— 完整解决方案教程

> **适用场景**：Google Antigravity 登录成功、Claude 等第三方模型可正常使用，但选择 Google 自家 Gemini 模型时报
> `User location is not supported` / `Detected location: CN` 等地区限制错误。
>
> **记录时间**：2026-12-10　|　**实测环境**：Windows 11 + Clash Party（mihomo-party）+ Google Antigravity 2.39.0
>
> **适用范围**：本教程的排查思路同样适用于 Clash / Clash Meta / Clash Verge / mihomo 等 Clash 系客户端。

---

## 目录

1. [问题现象](#一问题现象)
2. [根因分析：两层地区限制](#二根因分析两层地区限制)
3. [解决方案总览](#三解决方案总览)
4. [详细操作步骤](#四详细操作步骤)
5. [验证清单](#五验证清单)
6. [常见问题 FAQ](#六常见问题-faq)
7. [附录：配置模板 / 域名清单 / 日志速查](#七附录)

---

## 一、问题现象

### 1.1 典型报错

**报错 A（模型接口地域限制）：**

```json
{
  "error": {
    "code": 400,
    "message": "User location is not supported for the API use.",
    "status": "FAILED_PRECONDITION"
  }
}
```

**报错 B（账号地区不可用，出现在 Antigravity 语言服务器日志中）：**

```
W ... aicode_fallback.go:117] AICode request for fetch_config failed
  (failed to make AI Code FetchConfig request: PERMISSION_DENIED (code 403):
   Your location is not eligible for this service at this time. Detected location: CN.);
  falling back to CCPA
```

### 1.2 特征

- ✅ Google 账号可以正常登录（OAuth 流程成功）
- ✅ Claude 等第三方模型可以正常对话
- ❌ 选择 Google 自家 Gemini 模型时一直报地区限制
- ❌ 已经挂了美国 / 日本节点，依然报错

---

## 二、根因分析：两层地区限制

这是一个 **两层叠加** 的问题，只解决其中一层是不够的。

### 第一层：出口 IP 被判定为"机房 / 代理 IP"

Google 对 Gemini / Cloud Code / Antigravity 的模型接口有 IP 风控：

| IP 类型 | 典型特征 | Google 判定 |
| --- | --- | --- |
| 机房 / 数据中心 IP | VPS、云厂商、机场常用落地（AS 多为小型机房/云商） | ❌ 直接判定地区不支持 |
| 住宅 / 家庭宽带 IP | 电信/宽带运营商（如中华电信 Hinet、家宽 ISP） | ✅ 通常放行 |

> 典型报错：`400 FAILED_PRECONDITION: User location is not supported for the API use.`
>
> 现象：即使出口落点在美国（IP 查询显示 US），只要该 IP 属于机房段，一样会被拦。

### 第二层：Google 账号的"归属地区"（真正顽固的一层）

即使已经把出口换成干净的住宅 IP，Google 仍可能返回：

```
403 ... Detected location: CN.
```

原因是 Google 对 **账号本身** 有地区归属判定（注册地 / 账号国家关联）。中国/香港地区的账号会被直接拒绝，**与代理出口无关**。

> **为什么 Claude 能用、Gemini 不能用？**
> - Claude 走 Anthropic 的接口，只按 IP 判断地区（而且请求由 Google 服务器转发，出口本就是美国），所以正常。
> - Google 自家模型走 Google 自己的账号体系，会同时校验 **账号地区** 和 **请求 IP**。

### 1.3 一句话总结

> **"干净住宅出口" + "谷歌账号地区校准（人号合一）" 缺一不可。**

---

## 三、解决方案总览

```
┌─────────────┐      ┌──────────────────┐      ┌───────────────────────┐
│ Antigravity │─TUN─▶│   Clash Party    │─规则▶│ 🚀 Antigravity 专用组  │
│  (IDE/CLI)  │      │  (mihomo 内核)   │      │  （住宅 IP 节点优先）  │
└─────────────┘      └──────────────────┘      └──────────┬────────────┘
                                                          │
                                                          ▼
                                              ┌───────────────────────┐
                                              │ 住宅 IP 出口（如台湾  │
                                              │ Hinet / 日本家宽）    │
                                              └──────────┬────────────┘
                                                          │
                                                          ▼
                                              ┌───────────────────────┐
                                              │ Google 地区风控        │
                                              │ ① IP 层  ② 账号层     │
                                              └───────────────────────┘
```

**操作顺序：**

1. 配置 Clash 分流：Antigravity / Google AI 相关域名 → 专属策略组
2. 专属组选择 **住宅 IP** 节点（台湾 Hinet / 日本原生优先，机房节点兜底）
3. **触发 Antigravity 重新登录**（全程走新出口，让 Google 重新关联账号地区）
4. 验证日志：地区拒绝错误消失
5. 若仍然失败 → 用官方表单更正账号地区（见步骤 5）

---

## 四、详细操作步骤

### 步骤 1：Clash Party 分流配置

#### 1.1 关键数据目录（mihomo-party）

| 路径 | 说明 |
| --- | --- |
| `C:\Program Files\Clash Party\Clash Party.exe` | 主程序 |
| `%APPDATA%\mihomo-party\` | 数据目录 |
| `%APPDATA%\mihomo-party\override\` | **扩展配置（override）目录** |
| `%APPDATA%\mihomo-party\override.yaml` | 扩展配置清单 |
| `%APPDATA%\mihomo-party\profiles\` | 订阅配置（机场节点） |
| `%APPDATA%\mihomo-party\work\config.yaml` | 内核实际运行的合并配置（排错时看这个） |
| `%APPDATA%\mihomo-party\logs\core-*.log` | mihomo 内核日志（看流量实际走哪个节点） |

#### 1.2 添加「Antigravity 专用」策略组 + 分流规则

在 Clash Party 的 **「扩展配置 / Override」** 页面新建或编辑一个全局扩展配置，写入以下内容（完整模板见 [附录 B](#b-完整-override-配置模板)）：

```yaml
# 1. 长连接保活（防止 SSE 长思考断流）
disable-keep-alive: false
keep-alive-idle: 15
keep-alive-interval: 15

# 2. Antigravity / Gemini 专属出口组（住宅/原生 IP 优先，第一个为默认）
+proxy-groups:
  - name: "🚀 Antigravity 专用"
    type: select
    proxies:
      - "<你的台湾 Hinet 住宅节点>"
      - "<你的日本原生节点>"
      - "<备用的美国节点>"

# 3. 高优先级规则：把 Antigravity / Google AI 域名锁定到专属组
+rules:
  - DOMAIN,daily-cloudcode-pa.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,cloudcode-pa.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,aicode.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,jetski-webchannel.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,generativelanguage.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,aiplatform.googleapis.com,🚀 Antigravity 专用
  - DOMAIN-SUFFIX,antigravity.google,🚀 Antigravity 专用
  - DOMAIN-KEYWORD,antigravity,🚀 Antigravity 专用
  - DOMAIN-KEYWORD,cloudcode,🚀 Antigravity 专用
  - DOMAIN,oauth2.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,accounts.google.com,🚀 Antigravity 专用
  - DOMAIN-SUFFIX,googleapis.com,🚀 Antigravity 专用
```

> ⚠️ **注意**：mihomo-party 修改扩展配置文件后 **不会自动热应用**，需要到「扩展配置」页面点击 **「应用」** 才会生效。
> 而 **节点选择** 是内核持久化的（`store-selected`），重启后依然保留。

#### 1.3 确认规则生效

查看内核日志，确认 Antigravity 的流量走了专属组：

```powershell
Select-String -Path "$env:APPDATA\mihomo-party\logs\core-*.log" `
  -Pattern "aicode|cloudcode|generativelanguage" | Select-Object -Last 10
```

正常输出示例：

```
[TCP] 198.18.0.1:xxxx --> aicode.googleapis.com:443 match Domain(aicode.googleapis.com)
      using 🚀 Antigravity 专用[TW - 台湾 04]
```

### 步骤 2：选择住宅 IP 节点并验证

#### 2.1 如何判断节点是住宅还是机房 IP

用 IP 查询服务看出口 IP 的 ASN / 组织名称（运营商特征）：

```powershell
# 先选好节点，再通过 Clash 混合端口（默认 7890）访问
curl.exe -s -m 15 -x http://127.0.0.1:7890 https://ipinfo.io/json
```

判断标准：

| 特征 | 结论 |
| --- | --- |
| `org` 是宽带运营商（如 **AS3462 Data Communication Business Group**，中华电信 Hinet） | ✅ 住宅 IP，推荐 |
| `org` 是小型机房/云商（如 Fourplex Telecom、Sharktech、PEG TECH 等） | ❌ 机房 IP，容易被 Google 风控 |
| 国家为 **CN / HK** | ❌ 直接排除（Google 不支持该地区） |

> ⚠️ 注意：`http://127.0.0.1:7890` 走的是 **默认分组** 的路由。
> 想测「Antigravity 专用组」里某个具体节点的出口，最直观的方式是在 Clash Party 的 **「连接」页面** 查看 Antigravity 相关连接实际使用的节点；进阶做法见 [附录 E](#e-进阶脚本通过-mihomo-api-切换出口节点)。

#### 2.2 节点选择建议（实测结论）

| 节点类型 | 地区支持 | IP 性质 | 建议 |
| --- | --- | --- | --- |
| 台湾 Hinet 系节点（如 `TW - 台湾 04`、`TW - 台湾01`、`TW - 台北hinet - 05`） | ✅ 支持 | ✅ 住宅（AS3462） | **首选** |
| 日本"原生"节点 | ✅ 支持 | ✅ 住宅 | 次选（需实测连通性） |
| 美国节点（机房） | ✅ 支持 | ❌ 机房 | 仅作兜底，容易触发 IP 风控 |
| 香港节点 | ❌ **不支持** | — | **禁用** |

本次实测有效节点：`TW - 台湾 04`
- 出口 IP：`1.170.231.48`
- 归属：台湾 中华电信 Hinet（住宅），AS3462
- 延迟：约 1.5s（3/3 连通）

#### 2.3 验证出口地区（辅助手段）

```powershell
# 访问 google.com，若被 302 重定向到 google.com.hk，说明出口被 Google 判为港区
curl.exe -s -m 15 -x http://127.0.0.1:7890 -I https://www.google.com/ | Select-String "HTTP/|Location"
```

- 返回 `200 OK` 且无地区重定向 → 出口地区正常
- 返回 `302` 且 `Location` 指向 `google.com.hk` → 出口被判定为香港，**必须换节点**

### 步骤 3：触发 Antigravity 重新登录（关键步骤）

> 为什么必须重登：Google 会在登录时重新关联账号的「当前位置」。只有从干净出口重新登录，账号的地区判定才会被刷新。
> 这一步也对应 Antigravity 官方文档的建议：*"请退出登录并选择其他区域重新登录。"*

#### 3.1 操作流程

1. 确认 Clash Party 已开启、且「🚀 Antigravity 专用」组选的是**住宅节点**（建议开 TUN 模式，保证全局流量都走代理）
2. 打开 Antigravity → 右上角头像 → **Sign out（退出登录）**
3. 重新 **Sign in with Google**，浏览器登录页全程保持同一代理出口
4. 登录完成后，Antigravity 会自动刷新账号状态

#### 3.2 踩坑记录：Antigravity "秒退"

如果你是从脚本、终端或其他程序环境（而非开始菜单）启动 Antigravity，可能会遇到 **进程启动后立即退出（退出码 0）**。

原因：环境中存在 `ELECTRON_RUN_AS_NODE=1` 时，Electron 应用会以 Node 模式运行并立刻退出。

```powershell
# 检查
Get-ChildItem Env: | Where-Object { $_.Name -match "ELECTRON_RUN_AS_NODE" }

# 解决：清除该变量后再启动
Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue
Start-Process "C:\Users\<你的用户名>\AppData\Local\Programs\antigravity\Antigravity.exe"
```

> 普通用户从开始菜单/桌面快捷方式启动不会遇到此问题。
> 另注：不要用 `Start-Process -UseNewEnvironment` 的方式启动——会导致 `%USERPROFILE%` 等用户环境变量缺失，语言服务器会报错崩溃。

### 步骤 4：验证是否已放行

#### 4.1 检查地区拒绝是否消失

```powershell
$log = "$env:APPDATA\Antigravity\logs\language_server.log"
Select-String -Path $log -Pattern "Detected location|LOCATION_NOT_ELIGIBLE|User location is not supported" |
  Select-Object -Last 5
```

- **修复前**：几乎每分钟出现一次 `Detected location: CN`
- **修复后**：不再出现新的地区拒绝（旧记录还在是正常的，只看时间戳）

#### 4.2 检查模型接口是否正常

```powershell
Select-String -Path $env:APPDATA\Antigravity\logs\language_server.log `
  -Pattern "fetchAvailableModels|loadCodeAssist|fetchConfig" | Select-Object -Last 10
```

修复后应能看到请求 URL 且**后面不再跟随错误行**：

```
URL: https://daily-cloudcode-pa.googleapis.com/v1internal:fetchAvailableModels
URL: https://daily-cloudcode-pa.googleapis.com/v1internal:loadCodeAssist
```

#### 4.3 最终验证

在 Antigravity 中选择一个 **Gemini 模型**（如 Gemini 3 Pro / Gemini 4），发送一句测试消息：

- ✅ 正常回复 → 修复完成
- ❌ 仍报地区错误 → 进入步骤 5

### 步骤 5：账号地区校准（若仍失败）

如果干净住宅出口 + 重新登录后依旧报 `Detected location: CN`，说明账号归属地区需要官方更正。

1. 打开 Google 官方表单：**<https://policies.google.com/country-association-form>**
2. 选择 **与你的出口地区一致** 的支持地区（如：美国 / 台湾 / 新加坡）
3. 按表单要求填写说明（如：长期使用该地区网络、常用服务地区等）
4. 提交后等待审核（通常数个工作日）
5. 审核通过后：**退出 Antigravity 登录 → 用同一地区出口重新登录**

> **核心原则：人号合一**
> 账号地区 = 代理出口地区 = 常用网络地区，三者保持一致，能有效降低风控。

---

## 五、验证清单

- [ ] Clash 分流规则已生效：Antigravity / Google AI 域名全部走「🚀 Antigravity 专用」组
- [ ] 专属组节点为 **住宅 IP**（ASN 为宽带/家宽运营商，非机房）
- [ ] 出口国家/地区属于 Antigravity 支持地区（**非中国 / 香港**）
- [ ] 已从干净出口 **重新登录** Antigravity
- [ ] `language_server.log` 中不再出现新的 `Detected location: CN` / `User location is not supported`
- [ ] Antigravity 中 **Gemini 模型可正常对话**

---

## 六、常见问题 FAQ

**Q1：为什么登录成功，却用不了 Google 自家模型？**
A：登录（OAuth）不校验地区；但模型接口会同时校验 **IP 地区** 和 **账号地区** 两层，任一不满足就会被拒。

**Q2：为什么 Claude 可以用，Gemini 不行？**
A：Claude 走 Anthropic 接口，只按 IP 判断，且请求由 Google 服务器转发（出口为美国）；Gemini 走 Google 自己的账号体系，会校验账号归属地区。

**Q3：我已经挂了美国节点，为什么还报地区限制？**
A：两个可能：① 该节点是**机房 IP**，被 Google 风控；② 你的 **账号地区** 是 CN/HK。先换住宅节点，再重新登录，最后才是账号地区更正。

**Q4：节点间歇性超时怎么办？**
A：常见于机场节点质量或旧订阅。建议：① 在 Clash Party 里**更新订阅**；② 换其他住宅节点；③ 手动切换节点后重试（本教程实测中，台湾 Hinet 节点 3/3 连通，但整条链路偶尔会有 1 次超时，自动重试即可）。

**Q5：需要改系统时区/系统语言吗？**
A：一般**不需要**——Google 主要依据 IP 与账号地区判定。但如果条件允许，保持系统时区/语言与出口地区一致，整体更稳（配合"人号合一"）。

**Q6：重启电脑后配置会丢吗？**
A：不会。**节点选择** 由 Clash 内核的 `store-selected` 持久化；**分流规则** 保存在扩展配置文件里（修改后需在 UI 点「应用」一次）。

**Q7：只改 Clash 不改账号，能解决吗？**
A：只能解决第一层（IP 风控）。如果账号地区是 CN/HK，第二层仍会拦截，必须重登或更正账号地区。

---

## 七、附录

### A. 本机实测环境与路径

| 项目 | 值 |
| --- | --- |
| 操作系统 | Windows 11（用户目录 `C:\Users\<用户名>`） |
| 代理客户端 | Clash Party（mihomo-party），混合端口 `7890` / SOCKS `7891` / HTTP `7892` |
| Antigravity | `%LOCALAPPDATA%\Programs\antigravity\Antigravity.exe`（v2.39.0） |
| Antigravity 日志 | `%APPDATA%\Antigravity\logs\language_server.log` |
| Antigravity 凭据 | Windows 凭据管理器 → 目标 `gemini:antigravity`（OAuth token JSON） |
| mihomo 外部控制 | 命名管道 `\\.\pipe\MihomoParty\mihomo-admin-administrator-<用户>-<PID>`（无 TCP 端口） |
| 生效节点 | `TW - 台湾 04`（出口 `1.170.231.48`，台湾中华电信 Hinet 住宅，AS3462） |

### B. 完整 override 配置模板

见同目录文件：**`clash-antigravity-override.yaml`**

```yaml
# =====================================================================
# Antigravity / Gemini 专用扩展配置
#
# 问题：Google 对“机房 IP / 数据中心出口”会按不支持地区封禁，报
#   - 400 FAILED_PRECONDITION: User location is not supported for the API use.
#   - 403: Your location is not eligible for this service at this time. Detected location: CN.
#   哪怕该出口 IP 的落点在支持地区（如美国），也照样会被判定为不可用。
#
# 方案：Antigravity / Google AI 全量域名改走“住宅 / 原生 IP”出口：
#   台湾 Hinet 住宅线路优先（已验证真实住宅出口），日本原生次之；
#   机房节点仅作兜底，不再作为默认出口。
# =====================================================================

# 1. TCP Keep-Alive 保活，防止长思考/大输出 SSE 长连接被中间链路空闲掐断
disable-keep-alive: false
keep-alive-idle: 15
keep-alive-interval: 15

# 2. Antigravity / Gemini 专属出口组（住宅/原生 IP 优先，第一个为默认选中）
+proxy-groups:
  - name: "🚀 Antigravity 专用"
    type: select
    proxies:
      - "<台湾 Hinet 住宅节点，例如：TW - 台湾 04>"
      - "<台湾 Hinet 住宅节点，例如：TW - 台湾01>"
      - "<台湾 Hinet 住宅节点，例如：TW - 台北hinet - 05>"
      - "<日本原生节点>"
      - "<日本节点>"
      - "<新加坡节点>"
      - "<美国节点（机房，仅兜底）>"

# 3. 高优先级规则：Antigravity / Google AI 全量域名锁定到专属组
+rules:
  # Antigravity 核心推理、代码辅助、实时通道与自动更新
  - DOMAIN,daily-cloudcode-pa.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,cloudcode-pa.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,aicode.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,jetski-webchannel.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,generativelanguage.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,aiplatform.googleapis.com,🚀 Antigravity 专用
  - DOMAIN-SUFFIX,antigravity.google,🚀 Antigravity 专用
  - DOMAIN-KEYWORD,antigravity,🚀 Antigravity 专用
  - DOMAIN-KEYWORD,cloudcode,🚀 Antigravity 专用
  # Google 账号鉴权与基础 API（保持与推理同出口地区，避免鉴权异常）
  - DOMAIN,oauth2.googleapis.com,🚀 Antigravity 专用
  - DOMAIN,accounts.google.com,🚀 Antigravity 专用
  - DOMAIN-SUFFIX,googleapis.com,🚀 Antigravity 专用
```

### C. Antigravity / Google AI 相关域名清单

| 域名 | 用途 |
| --- | --- |
| `daily-cloudcode-pa.googleapis.com` | Cloud Code 模型接口（loadCodeAssist / fetchAvailableModels） |
| `cloudcode-pa.googleapis.com` | Cloud Code 主接口 |
| `aicode.googleapis.com` | AICode（Cloud AI Companion）接口：`/v1alpha:fetchConfig` |
| `jetski-webchannel.googleapis.com` | Remote Control / WebChannel 长连接 |
| `generativelanguage.googleapis.com` | Gemini API |
| `aiplatform.googleapis.com` | Vertex AI |
| `*.antigravity.google` | Antigravity 官网/更新 |
| `oauth2.googleapis.com` / `accounts.google.com` | 账号鉴权 |
| `*.googleapis.com` | Google API 兜底 |

### D. 日志关键字段速查

| 日志关键字 | 含义 |
| --- | --- |
| `Detected location: XX` | Google 判定的请求/账号位置；非支持地区则拒绝 |
| `LOCATION_NOT_ELIGIBLE` | AICode 通道地区不可用，自动回退到 CCPA 通道 |
| `User location is not supported for the API use` | 模型 API 的 IP/地区风控 |
| `falling back to CCPA` | AICode 失败后回退 Cloud Code 通道 |
| `UseAICodeMendel routing switch changed` | 新旧通道路由切换（AICode ↔ CCPA） |
| `Auth succeeded, refreshing features and managers` | 登录/鉴权成功 |
| `auth-login ... valid=false` | 鉴权失效（常见于刷新 token 网络失败） |

### E. 进阶：脚本通过 mihomo API 切换出口节点

mihomo-party 的内核外部控制使用 **命名管道**（不是 TCP 端口），管道名可在 `core-*.log` 中查看：

```
RESTful API pipe listening at: \\.\pipe\MihomoParty\mihomo-admin-administrator-<用户>-<PID>
```

可用 PowerShell 直接调用 API 查询/切换策略组节点（示例）：

```powershell
$pid = 22036   # 以实际内核/程序 PID 为准
$pipeName = "MihomoParty\mihomo-admin-administrator-<用户>-$pid"

function Invoke-Mihomo($method, $path, $body) {
  $pipe = [System.IO.Pipes.NamedPipeClientStream]::new(".", $pipeName, "InOut")
  $pipe.Connect(3000)
  $req = "$method $path HTTP/1.1`r`nHost: localhost`r`nConnection: close`r`n"
  if ($body) {
    $b = [Text.Encoding]::UTF8.GetBytes($body)
    $req += "Content-Type: application/json`r`nContent-Length: $($b.Length)`r`n"
  }
  $req += "`r`n"
  $rb = [Text.Encoding]::UTF8.GetBytes($req)
  $pipe.Write($rb, 0, $rb.Length)
  if ($body) { $pipe.Write($b, 0, $b.Length) }
  $pipe.Flush()
  $ms = [System.IO.MemoryStream]::new(); $buf = [byte[]]::new(65536)
  while (($n = $pipe.Read($buf, 0, $buf.Length)) -gt 0) { $ms.Write($buf, 0, $n) }
  $pipe.Dispose()
  [Text.Encoding]::UTF8.GetString($ms.ToArray())
}

# 查询组信息（返回 JSON，包含当前节点 now 与候选列表 all）
$group = [uri]::EscapeDataString("🚀 Antigravity 专用")
Invoke-Mihomo "GET" "/proxies/$group" $null

# 切换当前节点
Invoke-Mihomo "PUT" "/proxies/$group" '{"name":"TW - 台湾 04"}'
```

### F. 合规提示

本教程仅用于个人学习、跨境办公等合法用途的技术记录。使用代理服务时请遵守所在国家/地区法律法规，以及 Google、Anthropic 等相关服务的用户协议；请勿共享账号或使用他人身份信息注册账号。

---

## 八、修复前后对比（实测记录）

| 阶段 | 出口 | 出口性质 | Google 判定 | 结果 |
| --- | --- | --- | --- | --- |
| 修复前 | `US - 纽约 - 10`（147.90.235.234） | 美国机房 IP | `Detected location: CN` | ❌ 模型不可用 |
| 换住宅 IP 后（重登前） | `TW - 台湾01`（61.228.94.14） | 台湾 Hinet 住宅 | 仍报 `Detected location: CN` | ❌ 账号地区问题 |
| **重新登录 + 住宅 IP 后** | `TW - 台湾 04`（1.170.231.48） | 台湾 Hinet 住宅 | **无地区拒绝** | ✅ 模型接口正常 |
