# Adot for magpie（`opencode-adot-auth`）

把 [all.adot.ai](https://all.adot.ai/modu/home)（SKT 에이닷올）的网页端聊天接入 magpie 网关的**供应商插件**。装上后 magpie 里多出一个供应商 `adot` 和一个模型 `adot/adot-chat`，任何能接 magpie 的 Agent（Claude Code、Codex、OpenCode、Gemini CLI…）或 OpenAI 兼容客户端都能直接用它，不需要另外起代理进程，也不需要 API Key。

- 登录方式：**访客会话（免登录）** 或 **粘贴已登录浏览器的 Cookie**
- 协议：magpie 把 Agent 的请求（OpenAI Chat / Responses、Anthropic Messages、Gemini）统一翻成 OpenAI Chat Completions 交给插件；插件再翻成 adot 的"会话 + SSE 事件"，流式答案按 `chat.completion.chunk` 原路返回
- 零第三方依赖：只有 `index.mjs` + `adot-protocol.mjs` 两个文件，跑在 magpie 的 Bun 插件宿主里

## 安装

```bash
magpie plugin add opencode-adot-auth                      # npm（发布之后）
magpie plugin add github:luoye-cpu/adot-magpie-plugin    # 直接从 GitHub 仓库
magpie plugin add ./adot-magpie-plugin                    # 本地目录就地加载
```

或在 magpie 窗口里：**插件 → 发现** 搜 `adot`（npm 搜索 / 非官方插件 · GitHub 两种来源都能找到），或 **插件 → 已安装 → 添加插件** 填入包名、`github:luoye-cpu/adot-magpie-plugin` 或本地目录路径。

- **npm 包 / GitHub 仓库**：magpie 会把包下载到自己的插件目录并加载；npm 包在发新版后会在界面提示更新。
- **本地目录**：就地加载，magpie 每次启动都按目录当前内容加载，适合改代码调试。

想用网页分享链接打开某个插件的详情页（README、发布者、安装按钮）：

```
https://usemagpie.ai/p/opencode-adot-auth
https://usemagpie.ai/p/github/luoye-cpu/adot-magpie-plugin
magpie://plugin?name=opencode-adot-auth
```

## 登录

终端：

```bash
magpie plugin login adot
#   How do you sign in to Adot?
#     1. 访客会话（免登录）
#     2. 已登录账号的 Cookie
```

或在 magpie 窗口的插件页里点 `adot` 供应商那一行的登录按钮。

| 方式 | 说明 |
| --- | --- |
| 1. 访客会话（免登录） | 不需要输入任何东西，插件自动走 `/api/me` → `/login?type=anonymous` 拿到 `SESSION` + `DEVICE_SERIAL_NUMBER` 两个 Cookie 并保存。匿名访客**没有长期记忆**，同一会话内的上下文正常。Cookie 过期时插件会自动再建一个匿名会话。 |
| 2. 已登录账号的 Cookie | 先在浏览器登录 all.adot.ai，打开开发者工具 → 任意请求的请求头 → 把 `Cookie:` 整段粘贴过来（至少要有 `SESSION=…`，通常还有 `DEVICE_SERIAL_NUMBER=…`）。插件先用 `/api/me` 验证有效才保存。这类账号 Cookie 失效时**不会**静默降级成访客，而是提示重新登录（magpie 会把账号标记为需重新登录）。 |

登录信息保存在 magpie 的 `plugin-auth.json`（权限 600）里，键为 `adot`；`key` 是插件自己的 JSON 串（Cookie 罐 + `guest` 标记），不是厂商 API Key。**没有**使用真实已登录账号测试过方式 2（只验证了"匿名 Cookie 走方式 2"的完整流程），如果粘贴真实 Cookie 有问题，大概率是 Cookie 里缺少某个字段或已过期，欢迎把 `/api/me` 的响应脱敏后拿来排查。

验证：

```bash
magpie plugin                 # 应出现：adot (Adot, 1 models)  signed in
magpie provider test adot     # 应出现：✓ chat   xxx ms · adot-chat
magpie quota                  # 显示账号类型（访客会话 / 已登录账号），adot 没有公开的用量接口
```

## 使用

```bash
magpie claude adot/adot-chat   # 只适合普通问答；Claude Code 的工具调用用不了（见“限制”）
magpie codex  adot/adot-chat
```

任何 OpenAI 兼容客户端把网关当地址即可（本地网关默认 `http://127.0.0.1:3425/v1`，Key 用 `magpie`）：

```bash
curl http://127.0.0.1:3425/v1/chat/completions \
  -H "Authorization: Bearer magpie" -H "content-type: application/json" \
  -d '{"model":"adot/adot-chat","stream":true,"messages":[{"role":"user","content":"你好"}]}'
```

magpie 的路由组也可以把它当成员，例如 `magpie group add free-chat models=adot/adot-chat,deepseek/deepseek-chat routing=order`，`adot/adot-chat` 不可用时自动换下一个。

模型能力（`config` 钩子里的声明）：

| 字段 | 值 |
| --- | --- |
| id | `adot-chat`（Agent 里写 `adot/adot-chat`） |
| API | `@ai-sdk/openai-compatible`（Chat Completions，由 magpie 翻译其他协议） |
| 上下文 / 输出 | 128000 / 8192（名义值，上游没有公开这两个数字，按需可改 `index.mjs` 的 `MODEL`） |
| 工具调用 `tool_call` | `false` |
| 推理档位 `reasoning` | `false` |
| 输入 | 仅文本 |
| 价格 | 0（网页端访客免费） |
| 并发上限 `maxConcurrency` | 2（`package.json` 的 `magpie.maxConcurrency`，同一账号同时最多 2 个请求） |

## 工作原理（便于上游改版后排查）

```
Agent ──(Anthropic / Responses / Chat / Gemini)──▶ magpie 网关 127.0.0.1:3425
                                                       │ 统一翻成 OpenAI Chat Completions
                                                       ▼
                                    插件 loader.fetch(input, init)   ← adot-protocol.mjs
                                      1. 解析 messages → (system, turns)
                                      2. ConversationStore：命中原会话前缀 + 仅多一条 user？
                                         ├─ 是：复用 conversation_id，只发这一条新问题（fresh=false）
                                         └─ 否：新建 conversation，把 system + 历史 + 当前问题压平
                                                成一条 prompt 作为首条消息（fresh=true）
                                      3. POST /api/v1/events?agent_id=b2c_core_agent  （SSE）
                                      4. 取 block.delta 的 text 增量 → chat.completion.chunk
                                         （block.message 快照去重；history 事件兜底；error/done/canceled 收尾）
                                      5. 完成后 commit 会话；失败/取消时 abort 并 POST …/cancel
                                                       │ OpenAI SSE chunks
                                                       ▼
                                            magpie 网关翻回 Agent 的协议
```

细节：

- **会话复用**（`ConversationStore`）：OpenAI 客户端每次回传完整 `messages[]`，而 adot 按 `conversation_id` 维护上下文、只认新消息。缓存的签名（`[role, sha256(text)[:24]]`，含 assistant 回复）正好是本次消息的前缀且只多一条 `user` 消息时复用，并只把这条新消息发给上游；否则新建会话并压平 `[System] / [Conversation history] / [Current user message]` 发出，保证改 system prompt、编辑历史、分叉对话时语义仍正确。条目按凭据隔离，一个账号的 `conversation_id` 不会给另一个账号用。
- **流式先行打开**：在返回 HTTP 200 之前就完成 `createConversation` + `openEvents`，这样上游的 401/429/5xx 能以真实 HTTP 状态码返回给 magpie：429 参与故障切换/账号休息，401 标记账号，其他按 502 处理。未知模型（如 `adot/nope`，magpie 会把 `<anything>` 原样送到插件）返回 404 `model_not_found`。
- **401 自动重试**：访客账号 401 时会清掉 `SESSION` 重新匿名引导并重试一次；登录 Cookie 账号 401 直接报"登录已失效"。
- **取消**：Agent 断开 → `init.signal` 中止上游 fetch → 调 `/api/v1/events/<dialog_id>/cancel` 让上游停止生成，并丢弃该会话条目（adot 侧已有半截回答）。
- **usage**：上游不返回 token 数，`prompt_tokens` / `completion_tokens` 按 UTF-8 字节数 / 4 估算（`estimateTokens`），只是让网关的用量页有数可看，不是真实计费。
- **代理**：插件内部的 `fetch` 用全局 fetch，magpie 插件宿主会把 provider 自己的代理设置套到插件发出的 fetch 上。

## 限制

- **不支持工具调用（function calling）**。adot 网页协议没有工具/函数调用能力，`tool_call: false`；Agent 发来的 `tools` 会被忽略，模型只回文本。因此它适合问答、翻译、总结、分类，或作路由组的成员/兜底；**不适合** Claude Code、Codex 这类靠工具读写文件干活的编码 Agent（它们会收到一段纯文本回答而结束，无法执行工具）。
- **采样参数无效**：`temperature`、`top_p`、`max_tokens`、`stop`、`n>1`（直接 400）等不会传给上游（adot 请求体里没有这些字段）。
- **仅文本**：图片内容会被替换成 `[image omitted]` 占位符。
- **访客限制**：匿名访客没有跨会话长期记忆（会提示登录）；上游对访客有配额/限流但未公开，高频或批量调用可能收到 429/内容被拒；未做压测，建议个人自用，遵守 adot.ai 的服务条款。
- **协议为逆向所得**：上游前端改版可能失效；原始抓包与前端 JS 没有随仓库发布（保留在开发者的本地目录），需要时可按「工作原理」重新抓包对照。
- **登录 Cookie 方式**依赖浏览器里的会话，adot 若轮换 `SESSION` 需要在 magpie 里重新登录。

## 环境变量（可选）

| 变量 | 默认 | 含义 |
| --- | --- | --- |
| `ADOT_BASE` | `https://all.adot.ai` | 上游基地址 |
| `ADOT_AGENT_ID` | `b2c_core_agent` | adot 的 Agent id（全站目前只有这一个文本 Agent） |

## 开发与测试

magpie 首次用插件时会下载 Bun；本机已缓存的话可直接用同一个二进制跑测试：

```bash
BUN=~/.cache/magpie/bun/1.4.5/magpie-bun.exe
```

| 文件 | 作用 | 运行方式 |
| --- | --- | --- |
| `test/unit.test.mjs` | 18 个纯逻辑/翻译单测：uuid7、Cookie/Credential、parseMessages、buildPrompt、会话复用/丢弃、SSE 分块解析、`consumeDialog` 去重与兜底、`handleChat` 流式/非流式/错误映射 | `$BUN test test/unit.test.mjs` |
| `test/live.mjs` | 直连真实 all.adot.ai 的插件对象检查（不经过 magpie）：访客 authorize、loader.fetch 非流式/流式、多轮 `fresh=false`、system 压平 `fresh=true`、Cookie 方法校验、usage、坏请求 400 | `$BUN test/live.mjs` |
| `test/gateway_e2e.py` | 对运行中的 magpie 网关做 12 项端到端检查：`/v1/models`、OpenAI Chat（流式/非流式/多轮/未知模型 404）、Anthropic Messages（流式/非流式）、OpenAI Responses（流式/非流式） | `python test/gateway_e2e.py http://127.0.0.1:3499`（只需标准库） |

### 在隔离沙箱里跑 magpie（不要拿日常在用的 magpie 配置做实验）

```bash
SB=$(mktemp -d)                      # 或自己建一个空目录
m() { env HOME=$SB USERPROFILE=$SB XDG_CONFIG_HOME=$SB/.config XDG_CACHE_HOME=$SB/.cache \
          MAGPIE_ADDR=127.0.0.1:3499 magpie "$@"; }
m plugin add ./adot-magpie-plugin </dev/null
printf '1\n' | m plugin login adot    # 1 = 访客会话
m plugin --json                       # 看 methods / models / 加载错误
m provider test adot                  # ✓ chat xxx ms · adot-chat
# 起一个带网关的沙箱实例（Web 面板放 3500，网关 3499，避免两个端口撞车）：
m web --gateway --no-open --addr 127.0.0.1:3500
# 另一个终端：python test/gateway_e2e.py http://127.0.0.1:3499
```

Windows 上 `HOME` + `USERPROFILE` + `XDG_*` 都要指到沙箱；`magpie web` 的 `--addr` 不要和 `MAGPIE_ADDR` 用同一个端口（Web 面板先占住端口后，网关会误判"端口被别的 magpie 占了"）。`magpie plugin add ./adot-magpie-plugin` 是就地加载，不带 `@版本` 会按目录路径记录在沙箱的 `plugins.json` 里。

### 文件结构

```
adot-magpie-plugin/
├── package.json          # magpie 字段：name / icon / maxConcurrency 2 / summary；npm 包名 opencode-adot-auth
├── index.mjs             # 插件钩子：config / auth.methods / auth.loader / auth.usage；导出 AdotPlugin 与 _internal
├── adot-protocol.mjs     # adot 网页协议客户端 + OpenAI Chat 翻译 + ConversationStore（纯逻辑，无 magpie 依赖）
├── icon.svg              # 插件卡片图标（package.json 的 magpie.icon）
├── LICENSE               # MIT
├── README.md
├── .github/workflows/
│   └── publish.yml       # 发布 GitHub Release 时自动 npm publish
└── test/
    ├── unit.test.mjs     # bun test
    ├── live.mjs          # 真实上游、不经过 magpie
    └── gateway_e2e.py    # 经过 magpie 网关（OpenAI Chat/Responses + Anthropic Messages）
```

## 卸载

```bash
magpie plugin rm adot      # 或在 magpie 窗口：插件 → 已安装 → Adot → 移除；也可以传添加时的目录路径
```

目录插件是就地加载的，移除插件只是从 magpie 的 `plugins.json` 里删掉这一项并清掉 `plugin-auth.json` 里的登录项，不会删这个文件夹；会话 Cookie 仅用于这个插件，没有其他残留。

## 发布与收录（维护者）

magpie 有三条发现渠道，互不冲突：

| 渠道 | 需要做什么 | 生效时间 |
| --- | --- | --- |
| **npm 搜索**（插件 → 发现里搜索） | `npm publish --access public`。magpie 搜索向 npm 查询 `<关键词> opencode`，展示名字或 keywords 同时含 `opencode` 与 `auth`/`plugin`/`provider` 之一的包；`keywords` 里已带 `opencode`、`opencode-plugin`、`opencode-auth`、`opencode-provider`、`provider`、`auth`、`adot`、`에이닷` 等词。README 会成为 magpie 详情页里的说明。 | 发布后即可搜到 |
| **非官方插件 · GitHub**（插件 → 发现） | GitHub 公开仓库，根目录有 `package.json` 和可加载的入口，并给仓库打上 `magpie-plugin` topic。有 npm 包且 `repository` 指向该仓库时从 npm 安装，否则按仓库代码安装。 | magpie 约每 10 分钟查一次 GitHub，打标后几分钟出现 |
| **推荐列表**（社区 registry） | 向 [magpie-community/plugins](https://github.com/magpie-community/plugins) 的 `registry.json` 提 PR 加一项（`package`/`name`/`icon`/`providers: ["adot"]`/`summary.en`/`summary.zh`，自己的包不写 `community`）。属人工审核，可选。 | magpie 最多每 6 小时拉一次 |

发布命令：

```bash
# 1) 首次：在 GitHub 建空仓库 luoye-cpu/adot-magpie-plugin 后推送
git push -u origin main
# 2) 给仓库打 topic（网页 About 齿轮，或 gh repo edit --add-topic magpie-plugin）
# 3) 发 npm：本地登录后 npm publish，或在 GitHub 建 Release（需仓库 Secret NPM_TOKEN）
npm publish --access public
```

一个可选的推荐列表条目：

```json
{
  "package": "opencode-adot-auth",
  "name": "Adot",
  "icon": "https://raw.githubusercontent.com/luoye-cpu/adot-magpie-plugin/main/icon.svg",
  "providers": ["adot"],
  "summary": {
    "en": "all.adot.ai (Adot) chat as a provider for magpie: no API key needed, guest or cookie sign-in.",
    "zh": "把 all.adot.ai（에이닷올）网页端接入 magpie 网关：免 API Key，访客或 Cookie 登录。"
  }
}
```
