# 实践课5：Pi Agent 工具调用与会话恢复

| 项目 | 内容 |
| --- | --- |
| 姓名 / 学号 | 周怡君 / 202430224042 |
| 小组代码仓库 | https://github.com/star091221/pi-hunnu-2026 |
| 本地源码路径 | `F:\documents\pi-lab\pi-hunnu-2026` |
| 源码 commit | c3cc91632d0a1950fb122605b190233f2aa0006e |
| Node.js | v24.14.1 |
| 终端 | Windows PowerShell |
| 运行入口 | `node .\packages\coding-agent\dist\cli.js`（v1.5.2） |
| 本组标识 | `group-19` |

---

## 一、A 阶段：一次输入、两次模型调用、一次文件读取

### 1. 实际操作

在 `F:\documents\pi-lab\pi-hunnu-2026` 下新建 `handoff.txt`（UTF-8 无 BOM），内容两行：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile group-19
```

在**新会话**中输入（提问里只说文件名，不透露命令内容）：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

### 2. 观察记录

| 观察项 | 实际情况 |
| --- | --- |
| 终端出现的工具卡片 | `read F:/documents/pi-lab/pi-hunnu-2026/handoff.txt`，共 **1 次** |
| 模型调用次数 | **2 次**（第一轮拿到 toolCall，第二轮拿到正文） |
| 最终回复是否原样给出两行 | 内容一致，但模型用两条列表项输出（`- 待办：…`、`- 启动命令：…`），未保持纯两行格式 |
| `[P4]` 日志出现顺序 | 实测：`即将请求模型 → 工具结果已加入上下文 → 即将请求模型` |
| 会话 JSONL 的消息序列 | 实测 5 条：`system → user → assistant → toolResult → assistant` |

![S1 A 阶段：提问、read 工具卡片与两行回答](./S1-a-read-toolcall.png)

*图 S1：本轮实际画面。工具卡片里的路径为* `F:/documents/pi-lab/pi-hunnu-2026/handoff.txt`*，右下角模型为* `deepseek-v4.1-flash`*。*

![S2 A 阶段两次模型请求的日志证据](./S2-a-two-requests.png)

*图 S2：*`[P4]` *日志还原编码后只有三行——即将请求 → 工具结果 → 即将请求，对应“一轮输入、两次模型调用、一次工具执行”。*

> 为什么是两次：第一轮请求只带 `system + user` 和工具声明，模型返回的是 `toolCall`（还没有正文）；工具执行完，工具结果作为一条 `toolResult` 消息进入上下文，循环带着 `system + user + assistant(toolCall) + toolResult` 再请求一次，才拿到最终文本。这一点在会话文件里可以直接看到（见第二节末尾“会话文件结构”的实测记录）。

### 3. 图 1：单轮工具调用的代码级时序图

> 按职责分五条生命线。其中“模型请求层”内部含两个对象：**适配器**（本地代码）与**远端模型**（`models.hunnu.edu.cn`），这样能把“请求/响应”这一跳画清楚。

```mermaid
sequenceDiagram
    autonumber
    participant U as "用户"
    participant I as "交互与会话层<br/>interactive-mode.ts / agent-session.ts"
    participant A as "Agent 执行层<br/>agent.ts / agent-loop.ts"
    participant M as "模型请求层·适配器<br/>model-runtime.ts / openai-completions.ts"
    participant L as "模型请求层·远端模型<br/>models.hunnu.edu.cn"
    participant R as "read 工具<br/>core/tools/read.ts"

    U->>I: 输入“请用 read 工具读取当前目录的 handoff.txt…”
    Note over I: setupEditorSubmitHandler() 里 defaultEditor.onSubmit（interactive-mode.ts:3325）
    Note over I: 不是 / 开头的命令 → onInputCallback(text)，否则 pendingUserInputs.push(text)（3516-3519）
    I->>I: 主循环 while(true)：getUserInput() → session.prompt(userInput)（1292-1296）

    I->>A: AgentSession.prompt()（agent-session.ts:2175）
    Note over I,A: _preparePrompt()（2215）→ _startRun()（1956）→ await this.agent.prompt(messages)（1982）
    A->>A: Agent.prompt()（agent.ts:382）→ runPromptMessages()（441）→ runAgentLoop()（446）
    A->>A: runLoop()（agent-loop.ts:172），内层 while 进入第一轮

    A->>M: streamAssistantResponse()（391）：convertToLlm()（405）→ streamFunction(config.model, llmContext, …)（414）
    M->>M: ModelRuntime.streamSimple()（model-runtime.ts:744）→ prepareRequest() → provider.streamSimple()（776）
    M->>L: streamSimple()（openai-completions.ts:720）→ client.chat.completions.create(..., stream: true)（385）
    Note over M,L: HTTP POST {baseUrl}/chat/completions，baseURL 来自 models.json 的 hunnu 配置（778）
    L-->>M: SSE：start / text_start / text_delta / toolcall_delta / toolcall_end / done
    M-->>A: AssistantMessageEventStream，for await (const event of response)（426）

    A->>I: emit message_update（447）
    I->>U: handleEvent case "message_update"（3649）→ streamingComponent.updateContent() → requestRender()
    Note over U,I: 用户先看到文字流，以及 read 工具卡片（toolCall 分支，3655-3679）

    A->>A: 从助手消息里筛出 toolCall（268）→ executeToolCalls()（279 / 520）
    A->>A: executeToolCallsSequential()（542）→ prepareToolCall() → executePreparedToolCall()（826）
    A->>R: prepared.tool.execute(id, args, signal, onUpdate)（837）→ read.ts execute()（245）
    R->>R: resolveReadPathAsync()（267，相对 cwd）→ ops.access()（270）
    R->>R: isStreamableRange() 为真 → selectLinesFromStream()（302）
    R->>R: readLocalFileChunks()（81）→ handle.createReadStream()（88）
    Note over R: 逐块 decode（stream 选项），只保留要显示的行（213-217）；本例走流式读取，不是整文件 readFile
    R-->>A: 返回文本块，两行原文

    A->>A: createToolResultMessage() → emit message_start/message_end（toolResult）
    A->>I: AgentSession 在 message_end 里 appendMessage()（agent-session.ts:1214-1232）→ 写入会话 JSONL
    Note over A: Agent.processEvents()（agent.ts:575）把工具结果 push 进 messages（587）；agent-loop 里 currentContext.messages.push(result)（284）
    Note over A: hasMoreToolCalls = !terminate 仍为 true → 内层 while 回到本轮开头（306）

    A->>M: 第二次 streamAssistantResponse()（251 的循环再回 391）
    Note over M,L: 第二次请求体：system + user + assistant(toolCall) + toolResult
    M->>L: 同一适配器、同一模型，再次 POST /chat/completions
    L-->>M: SSE：纯文本 delta → done
    M-->>A: message_end（466）
    A->>I: handleEvent case "message_end"（3685）→ updateContent(final, false) → requestRender()
    I-->>U: 终端显示两行待办与启动命令
```

### 4. 图上每个节点对应的源码位置

| 环节 | 真实函数 / 语句 | 文件与行 |
| --- | --- | --- |
| 输入入口 | `this.defaultEditor.onSubmit = async (text) => {…}` | `modes/interactive/interactive-mode.ts:3325` |
| 送入主循环 | `this.onInputCallback(text)` / `pendingUserInputs.push(text)` | 同上 `3516-3519` |
| 主循环 | `while (true) { const userInput = await this.getUserInput(); await this.session.prompt(userInput); }` | 同上 `1292-1296` |
| 会话层入口 | `async prompt(text, options)` | `core/agent-session.ts:2175` |
| 启动运行 | `_startRun()` → `await this.agent.prompt(messages)` | `core/agent-session.ts:1956 / 1982` |
| Agent 入口 | `async prompt(input, images)` → `runPromptMessages()` → `runAgentLoop()` | `packages/agent/src/agent.ts:382 / 441 / 446` |
| 循环主体 | `runLoop()`，内层 `while (hasMoreToolCalls || pendingMessages.length > 0)` | `packages/agent/src/agent-loop.ts:172 / 192` |
| 请求模型 | `streamAssistantResponse()` → `streamFunction(...)` | 同上 `391 / 414` |
| 适配器 | `ModelRuntime.streamSimple()` → `prepared.provider.streamSimple()` | `core/model-runtime.ts:744 / 776` |
| 远端请求 | `streamSimple()` → `client.chat.completions.create(params, requestOptions)` | `packages/ai/src/api/openai-completions.ts:720 / 385` |
| 事件回流 | `for await (const event of response)`；`emit({ type: "message_update" })`；`message_end` | `agent-loop.ts:426 / 447 / 466` |
| 渲染回复 | `case "message_update"` / `case "message_end"` → `updateContent()` → `requestRender()` | `interactive-mode.ts:3649 / 3685` |
| 工具分发 | `executeToolCalls()` → `executeToolCallsSequential()` → `executePreparedToolCall()` | `agent-loop.ts:520 / 542 / 826` |
| 工具执行 | `prepared.tool.execute(...)` | `agent-loop.ts:837` |
| read 实现 | `execute()` → `resolveReadPathAsync()` → `selectLinesFromStream()` | `core/tools/read.ts:245 / 267 / 302` |
| 文件系统调用 | `readLocalFileChunks()` → `handle.createReadStream({ end, autoClose: false })` | `core/tools/read.ts:81 / 88` |

### 5. 一处需要说明的细节

- **read 实际是流式读取，不是缓冲区整读。** `defaultReadOperations` 提供了 `createReadStream`（`read.ts:70`），当 `offset/limit` 属于“可流式范围”时（本例两者都为空，`isStreamableRange` 返回真），走 `selectLinesFromStream()`；只有 `operations` 没有 `createReadStream`，或 offset/limit 是小数、负数时，才退回 `selectLinesFromBuffer(await ops.readFile(path))`（`read.ts:308`）。
- 流式路径只把要显示的若干行留在内存里，其余行只计数（`read.ts:142-227`），所以 1 MB 以上的大文件也不会整份进内存。

---

## 二、B 阶段：恢复旧会话 vs 新建会话

### 1. 实际操作

1. 在 A 阶段会话里按 `Ctrl+D` 退出。

2. 同一目录重新启动：`node .\packages\coding-agent\dist\cli.js -c`，确认终端回显 A 阶段聊天记录后，输入：

   > 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

3. 在同一会话里输入 `/new`，用同一个模型，输入**完全相同**的一句话。

### 2. 两次对照记录

| 对照项 | 恢复旧会话（`-c`） | 新建会话（`/new`） |
| --- | --- | --- |
| 是否看到 A 阶段记录 | 是：启动后回显了 A 的提问、`read` 卡片与两行回答（S3） | 否：只显示 `✓ New session started`，其后空白（S5） |
| 是否调用工具 | **0 次** | **0 次** |
| 回答里的启动命令 | **完整写出** `npm run demo -- --profile group-19` | 明确说明“我没有本次会话之前的信息”，无法给出命令 |
| 结论 | 命令来自恢复出的 `toolResult`，未重读文件 → 确实用了会话历史 | 历史为空 → 无法复述 |

两次对照的回答节选：

- 恢复分支（S4）：

  > README 启动说明草稿（只用本次会话已有信息）：  
  > 启动
  >
  > ```bash
  > npm run demo -- --profile group-19
  > ```
  >
  > …（随后说明交接单缺少前置条件、参数含义等信息）

- 新建分支（S5）：

  > 我没有本次会话之前的信息，因此无法引用任何“上次的待办”或“交接单”。  
  > … 完整启动命令：我不知道该启动什么…我不会凭空编一条启动命令写进 README…

![S3 恢复旧会话：-c 启动后回显 A 阶段记录](./S3-b-continue-history.png)

*图 S3：顶部是* `-c` *启动命令，中部是 Pi 从会话文件重建出的历史消息（含* `read` *卡片），底部的 session id* `01a235c1…` *与 A 阶段 JSONL 文件名一致，说明恢复的是同一份会话。*

![S4 恢复分支的回答](./S4-b-continue-answer.png)

*图 S4：回答写出完整命令* `npm run demo -- --profile group-19`*；画面里的* `read` *卡片来自恢复的历史，本轮没有新增工具调用。*

![S5 新建分支的回答](./S5-b-new-answer.png)

*图 S5：*`/new` *之后同一句提问，模型明确表示没有本次会话之前的信息，无法给出命令。*

工具调用次数的证据：B 阶段 stderr 日志里只有 **2 条** `[P4] Agent 即将请求模型`、**0 条** `[P4] 工具结果已加入上下文`，即两个分支各请求一次模型，都没有触发工具（S6）。

![S6 B 阶段：两次请求、零次工具调用](./S6-b-no-tool-calls.png)

*图 S6：B 阶段日志只有两行“即将请求模型”，没有“工具结果已加入上下文”。*

会话文件的实测变化：

| 分支 | 文件 | 消息序列 |
| --- | --- | --- |
| A → 恢复后继续提问 | `2026-12-02T07-56-53-354Z_01a235c1-a6e9-7647-a503-60bee196c149.jsonl` | `system → user → assistant → toolResult → assistant → user → assistant`（5 条变 7 条） |
| `/new` 新会话 | `2026-12-02T08-41-44-603Z_01a235ea-b79a-7713-9896-f392c6cd04da.jsonl` | `system → user → assistant`（仅 3 条） |

恢复分支是在**同一个文件末尾追加**了新的 `user + assistant`，所以历史仍在；新会话是**另一个文件**，只有本轮三条消息。

### 3. 图 2：恢复旧会话与新建会话的对照

```mermaid
flowchart TD
    S["A 阶段已结束：Pi 已读取并回答了启动命令<br/>会话文件里依次是 system / user / assistant(toolCall) / toolResult / assistant"]
    S --> X["退出 Pi（Ctrl+D）"]
    S --> N0["在会话内输入 /new"]

    subgraph LEFT["左分支：恢复旧会话"]
        X --> L1["node ./packages/coding-agent/dist/cli.js -c<br/>args.ts:111 把 -c 记为 continue"]
        L1 --> L2["main.ts:479 SessionManager.continueRecent(cwd, sessionDir)"]
        L2 --> L3["findMostRecentSession()（session-manager.ts:750）<br/>按修改时间取该目录最新的 .jsonl"]
        L3 --> L4["loadEntriesFromFile()（628）→ _setSessionFile()（1037）<br/>按 parentId 链还原出消息序列"]
        L4 --> L5["buildSessionContext()（577）<br/>→ sdk.ts:403 new Agent({ initialState: { messages: existingSession.messages } })（409）"]
        L5 --> L6["用户输入：接着上次的待办，起草启动说明…"]
        L6 --> L7["请求体：恢复的 system + user + assistant(toolCall) + toolResult + assistant<br/>再加这次的新 user 消息"]
        L7 --> L8["模型能直接引用 toolResult 里的命令原文<br/>不调用工具也能写出完整命令"]
    end

    subgraph RIGHT["右分支：新建会话"]
        N0 --> R1["handleClearCommand()（interactive-mode.ts:7117）<br/>→ runtimeHost.newSession()（agent-session-runtime.ts:226）"]
        R1 --> R2["SessionManager.create(cwd, sessionDir)<br/>生成一个新的空 .jsonl"]
        R2 --> R3["createRuntime() 重新建会话<br/>buildSessionContext() 为空，Agent 只有 system 消息"]
        R3 --> R4["用户输入完全相同的这句话"]
        R4 --> R5["请求体：system + 本次 user 消息"]
        R5 --> R6["历史里没有 handoff.txt 的命令<br/>模型只能说明缺少命令"]
    end
```

### 4. 两条分支的源码依据

| 分支 | 关键调用 | 文件与行 |
| --- | --- | --- |
| `-c` 参数解析 | `else if (arg === "--continue" || arg === "-c")` | `cli/args.ts:111` |
| 选最近会话 | `SessionManager.continueRecent(cwd, sessionDir)` | `main.ts:479` |
| 找最新文件 | `findMostRecentSession(sessionDir, cwd)`，过滤 `.jsonl` | `core/session-manager.ts:750-755` |
| 读入条目 | `loadEntriesFromFile(filePath)` / `_setSessionFile()` | `core/session-manager.ts:628 / 1037` |
| 恢复成消息 | `buildSessionContext()` → `sessionEntryToContextMessages()` | `core/session-manager.ts:577 / 439` |
| 注入 Agent | `new Agent({ initialState: { …, messages: existingSession.messages } })` | `core/sdk.ts:403-409` |
| `/new` | `handleClearCommand()` → `runtimeHost.newSession()` → `SessionManager.create()` | `interactive-mode.ts:7117` / `agent-session-runtime.ts:226-239` |

**会话文件位置**：`C:\Users\hp\.pi\agent\sessions\--F--documents-pi-lab-pi-hunnu-2026--\*.jsonl`（目录名由 cwd 编码得到，见 `getDefaultSessionDir()`，`session-manager.ts:597`）。本次 A 阶段实际生成的会话文件是 `2026-12-02T07-56-53-354Z_01a235c1-a6e9-7647-a503-60bee196c149.jsonl`，按行解析后只有 5 条 message：`system → user → assistant → toolResult → assistant`，与图 1 的两次请求完全对应；其中 `assistant` 那一条带 `toolCall` 块，`toolResult` 那一条就是 `read` 的返回原文。

---

## 三、功能定位：从操作回到“改哪里”

| 你想改的行为 | 功能入口 | 实际调用路径 | 适合修改的位置 |
| --- | --- | --- | --- |
| 回车提交后的输入处理 | `interactive-mode.ts` 的 `onSubmit` / 主循环 | `onSubmit → getUserInput → AgentSession.prompt` | `setupEditorSubmitHandler()`（3325）前后；`/` 命令分支也在这里 |
| 一轮里调几次模型 | `agent-loop.ts` 的 `runLoop` | `runLoop → streamAssistantResponse → 工具执行 → 回环` | `runLoop()`（172）的 `hasMoreToolCalls` 与 `finishTurn` 判定（306） |
| 换模型 / 换网关 | `model-runtime.ts` 的 `streamSimple` | `ModelRuntime.streamSimple → provider.streamSimple → OpenAI client` | `models.json` 的 `baseUrl`、`api`；`openai-completions.ts:720/385` |
| 工具并行还是串行 | `agent-loop.ts` 的 `executeToolCalls` | `executeToolCalls → sequential / parallel` | `executeToolCalls()`（520-535）与 `toolExecution` 配置 |
| 工具权限 / 拦截 | `beforeToolCall` / `afterToolCall` 钩子 | `prepareToolCall → executePreparedToolCall → finalize` | `agent-loop.ts:826` 前后；`runToolCall()`（816） |
| read 的行数上限、编码 | `core/tools/read.ts` | `execute → selectLinesFromStream / selectLinesFromBuffer` | `read.ts:245`、`readLocalFileChunks()`（81）；`DEFAULT_MAX_LINES/MB` |
| 消息落盘格式 | `AgentSession` 的 `message_end` 分支 | `message_end → sessionManager.appendMessage` | `agent-session.ts:1214-1232`；`appendMessage()`（`session-manager.ts:1222`） |
| 恢复策略（选哪个会话） | `SessionManager` 静态方法 | `continueRecent → findMostRecentSession → buildSessionContext` | `session-manager.ts:1811 / 750 / 577` |
| 新会话初始化 | `AgentSessionRuntime.newSession` | `newSession → SessionManager.create → createRuntime` | `agent-session-runtime.ts:226-259` |

---

## 四、证据截图

| 编号 | 内容 | 文件 |
| --- | --- | --- |
| S1 | A 阶段：提问、read 工具卡片、两行回复 | `./S1-a-read-toolcall.png` |
| S2 | A 阶段：`[P4]` 两轮日志（即将请求 → 工具结果 → 即将请求，还原编码后） | `./S2-a-two-requests.png` |
| S3 | `-c` 启动后回显 A 阶段记录 | `./S3-b-continue-history.png` |
| S4 | 恢复会话的回答（含完整命令、无工具调用） | `./S4-b-continue-answer.png` |
| S5 | `/new` 后同一提问的回答（说明缺少命令） | `./S5-b-new-answer.png` |
| S6 | B 阶段 `[P4]` 日志：2 条“即将请求模型”、0 条“工具结果”，证明两个分支都没调工具 | `./S6-b-no-tool-calls.png` |

---

## 五、结论

1. 用户的一次回车，只产生一条 `user` 消息，但可以触发**多轮**模型调用；循环的继续条件是“这一轮助手消息里还有 `toolCall`”，而不是用户又输入了一次。
2. `read` 工具是本地工具，不经模型：模型只输出 `toolCall` 参数，真正读盘发生在 `agent-loop.ts:837 → read.ts:245`，读法为 `fs.open` + `createReadStream` 的**流式分块**读取。
3. 会话恢复的本质是**把 JSONL 里的消息条目重建成** `Agent` **的初始** `messages`（`sdk.ts:409`），所以恢复后会话的“记忆”与 A 阶段完全一致；`/new` 换的是 `SessionManager` 与 `Agent`，历史自然为空。