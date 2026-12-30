# Smart Git — 你的 AI 智能提交助手

> 告别随手 `git add .` 和绞尽脑汁写 commit message 的日子。选择性暂存、AI 自动生成规范提交信息、多平台并发竞速与实时预览，让每一次提交都干净清楚。

Smart Git 是一套命令行 Git 增强工具，安装在 GitHub Packages（包名 `@wxyy-org/smart-git`），安装后通过 `git lna`、`git agm`（别名 `git aigcm`）、`git agm-init` 这些标准 Git 子命令使用。它不会替代 Git，而是把最常用的「暂存 → 生成 → 确认 → 提交」串成顺手的流程：

- 不想全部提交？用 `git lna` 交互式勾选要暂存的文件
- 写不出 commit message？用 `git agm` 让 AI 根据暂存区 diff 生成规范提交信息
- 一次改了很多不相关文件？用 `git agm -g` 让 AI 按功能拆成多个提交组
- 改动太大超出 AI 上下文？自动分批摘要，逐块压缩后再生成提交信息

所有提交最终都执行标准的 `git commit -F -`，完整触发你已有的 Git Hooks（husky、lint-staged、commitlint 等），默认绝不使用 `--no-verify`。

---

## 核心功能

### 1. 选择性暂存 — `git lna`

`git lna`（list not added）列出工作区相对索引的未暂存文件（含未跟踪但未被 `.gitignore` 忽略的文件），每行标注中文状态（`修改`/`新增`/`删除`/`重命名`/`未跟踪` 等）：

- 空格键勾选/取消，`Enter` 确认暂存
- 光标到列表底部不循环回顶部（`loop: false`），超过一页按页滚动显示
- `Ctrl+C` 取消并退出（退出码 `130`），已暂存的内容完全不变

### 2. AI 生成提交信息 — `git agm` / `git aigcm`

`git agm`（`git aigcm` 与 `git agm` 指向同一个入口，用法完全一样）读取暂存区文件与 diff，生成符合 Conventional Commits 的中文提交信息：

- **内置默认类型与 emoji**：`feat` ✨、`fix` 🐛、`docs` 📝、`refactor` ♻️、`test` ✅、`style` 💄、`chore` 🔧、`perf` ⚡、`ci` 👷、`build` 🏗️（可在 `commitlint.types` 与 `ruleEngine` 中调整）。
- **支持多种 AI 后端（可同时配置多个并发竞速）**：
  - OpenAI 兼容接口（`type: openaiCompat` 或 `openai`）：阿里云百炼、公司私有网关、vLLM、OMLX、LiteLLM 等
  - Ollama 本地服务（`type: ollama`）
  - Anthropic 原生或兼容网关（`type: anthropicCompat` 或 `anthropic`）
  - 本机 Claude Code CLI（`type: claudeCli`，需已安装 `claude` 命令）
  - 本地 headless CLI（`type: cli` + `adapter: codex | grok | muse | claude | custom`）：直接调用本机已登录的 AI 命令行，无需 API Key 环境变量
- **并发竞速、快者优先**：多个 provider 同时发起请求，第一家成功立即进入确认页，慢的平台继续后台跑；慢平台后来成功了会自动补进候选列表，你可以按 `↑`/`↓` 切换对比，选择喜欢的版本再提交。若把 `ai.race.enabled` 设为 `false`（或只有 1 个 provider），则按列表顺序串行调用，首个成功即返回。

### 3. 新版「链路状态 + 候选」确认界面与只读查看器

确认页不再是一张老式表格加底部问答，而是合并的链路状态列表 + 实时预览 + 底部按钮栏：

- **合并列表块**：1 行 `链路状态  X/Y 完成 · 最快 <平台> <耗时> · 成功 <成功数> 个 · 失败 <失败数> 个` 标题（`链路状态` 白粗、`完成` 后缀白、` · 最快 ` 白；最快段条件不变；成功/失败计数始终显示、pending 不计入：`done < total` 分子红分母绿斜杠白、`done === total` 分子分母绿斜杠白；`成功`/`失败` 标签均为白，数字分别为绿与红（失败为 0 时数字灰）；徽标列固定宽 Box + padDisplay 对齐名称列）+ 每个平台一行固定列排版（指针 `❯`、名次徽标 `🥇`/`🥈`/`🥉` 或 `4.`、`◌` pending、`✗` 失败、平台名、模型（宽屏显示）、HTTP 状态码或 `…`/`ERR`、耗时按阈值分色加粗（`<5s` 白粗、`5–15s` 黄粗、`≥15s` 红粗）或 pending 黄 `检测中` 不加粗）。列表顺序为已完成候选（按返回先后）在前、pending 居中、失败行在最后。
- **按行切换平台**：`↑`/`↓`（或 `←`/`→`）循环切换，数字键 `1`–`9` 直达第 N 行；选中按平台 id 锁定，后续慢平台返回**不会抢焦点、不会跳台**。
- **底部按钮栏**：`Tab` / `Shift+Tab` 切换高亮按钮，`Enter` 执行当前高亮按钮；激活按钮为青色加粗（无 `❯` 指针）。也可以直接按单键快捷键操作。
- **只看当前平台的确认结果**：按 `y` 确认当前已完成的候选并提交；选到生成中或失败的平台时按 `y` 不会误提交。
- **`v` 内置只读查看器**：标题上下各空一行，标题精简为 `查看提交信息（只读） · <平台名>`（`查看提交信息（只读）` 白粗、` · ` 默认色、平台名绿色，标题不含 Esc/行数；行数与 Esc 提示仍在底部行），审计行只在查看器过滤（主确认页保留），固定 4 行头部/尾部开销保证整帧不超 `rows - 2`；查看完整提交原文（生成中看实时快照、失败看完整错误原文），支持 `↑`/`↓`（或 `j`/`k`）、`Space`/`PageDown`、`PageUp` 翻页滚动，`Esc` 或 `q` 直接返回确认页（不需要 `:q`）。查看器内按 `y` 或 `Enter` 不会误提交；查看期间其它平台照常后台更新，不会切走你正在看的内容或重置滚动位置。
- **折叠不丢内容**：终端窗口太矮时预览区自动折叠并显示 `… 还有 N 行未显示（按 V 查看全文）`——按 `V`（`v`）看全文，或按 `e` 进编辑器编辑完整原文。
- **安全退出**：`n` 和 `q` 都是取消本次提交（打印 `操作已取消`、退出码 `0`）；`Ctrl+C` 中断退出（退出码 `130`）。两种都不会回滚你已暂存的文件。

按键速查（多平台确认页）：

| 按键 | 作用 |
| --- | --- |
| `↑`/`↓`、`←`/`→` 或数字 `1`–`9` | 切换选中平台 |
| `Tab` / `Shift+Tab`，`Enter` | 切换底部按钮高亮并执行高亮按钮 |
| `y` | 提交当前已完成的平台候选（生成中/失败行无效） |
| `r` | 重新生成 |
| `e` | 用外部编辑器编辑完整提交信息（`$EDITOR` > `$VISUAL` > `vim`，支持 `code --wait`） |
| `v` | 打开只读查看器看完整原文（查看器内 `Esc` 或 `q` 返回） |
| `n` / `q` | 取消本次提交（exit 0） |
| `Ctrl+C` | 中断退出（exit 130，暂存区不变） |

> 小提示：界面里虽然显示 `Q 退出` 按钮，但代码里 `q` 与 `n` 行为一致，都只是取消本次提交，不会执行提交。

### 4. 流式预览（`ai.streamPreview`，默认开启）

- 当你配置了多个 `openaiCompat`/`openai` 平台并发竞速时，如果选中的平台还没跑完但正在通过 HTTP SSE 输出内容，预览区会**实时显示它正在生成的标题与要点**（从增量 JSON 中提取，过滤 `<think>` 思考过程与代码围栏）。
- 该平台完成后自动把预览替换成正式格式化好的提交信息，并解除「生成中不可提交」状态，此时按 `y` 即可提交。
- HTTP SSE 流式只在**直接生成提交信息主路径**的 `openaiCompat`/`openai` 类型生效；`type: cli` 支持约 40ms 节流的基础原始输出快照预览（完成后同样替换为正式结果，CLI 的 JSON/JSONL 包装原样预览时中间态可能显示原始片段）；分组模式与分批摘要路径不开启流式预览，`ollama`/`anthropic`/`claudeCli` 暂不支持流式（生成期间显示提示，完成后正常给候选）。
- 网关不支持流式（HTTP 400）、返回完整 JSON 或中途断流时会自动回退非流式请求；但 401/403 鉴权与额度错误不会盲目重试，会直接标失败并展示原始错误。设 `ai.streamPreview: false` 可彻底关闭 HTTP 流式。

### 5. 分组提交 — `git agm -g`

大改动不想揉成一个 commit？用 `git agm -g`（或 `--group`）：

1. **AI 先给整体分组方案（多平台可选）**：按功能语义拆分，多平台同时出方案并在统一「链路状态」列表里按返回先后排列（`🥇`/`🥈`/`🥉`）。选中某平台即可预览它的分组摘要：主预览为 `📋 AI 建议的提交分组方案` + 旧版 `│` 导轨与序号徽标风格，**每组只放标题徽标行 + `└─ 本分组：N 个文件，约 X 行变更（+A / -D）` 统计行**（统计来自 `git diff --cached --numstat` 真实增删行按组累加，二进制按 0 计），组间空一行、末尾 `共 N 组`，不再逐行列出文件路径；想看具体文件按 `V` 在只读查看器里看每组完整文件清单（标题 + 统计 + `├─`/`└─` 文件树）。若 AI 漏分了某个暂存文件会自动归入「其他未分类变更」组；AI 编造的非暂存路径会被忽略并提示；某平台 JSON 解析失败标为失败行，不影响其它平台。
2. **你决定分组是否靠谱**：TTY 下使用与主确认页一致的 Ink 选择界面——`↑/↓`（或数字 `1`–`9`）切换平台方案预览，`Tab` 切底部按钮，`Enter` 执行高亮按钮；`Y` 采用当前平台方案、`R` 重新分组、`V` 打开只读全文查看器（每组统计 + 完整文件列表，`Esc`/`Q` 返回，查看器内 `Y` 无效）、`N`/`Q` 取消（取消不改动暂存区，退出码 0；`Ctrl+C` 同样取消退出 0）。`activeId` 锁定，后台慢平台方案到达不会打断你正在看的方案。**非 TTY 回退**为原有 `renderGroupPlan` 预览（逐组列文件树、每组最多展示 8 个文件，超出 `… 其余 N 个文件`）+ 文本输入 `y`/`r`/`n`（输入后回车）：`y` 接受、`r` 重新分组、`n` 取消。
3. **逐组确认并提交（同一套确认界面 + 组号标签）**：采用方案后，程序逐组执行「重置暂存索引 → 只 `git add` 这一组文件 → AI 为该组生成提交信息 → **再弹一次主确认页同款的多平台确认界面**」，界面顶部有当前组上下文标签（如 `第 1/3 组：✨ feat: 登录功能新增`，非 TTY 打印 `━━━ 处理第 i/N 组 … ━━━` 组头），组内同样可切换不同平台的 message 候选。每组按 `y` 提交、`n` 跳过本组、`q` **跳过剩余所有组**、`r` 重新生成、`e` 编辑后再确认（注意：这里的 `q` 是跳过剩余组，与普通模式 `q` 取消本次不同）。
4. **取消/跳组也不丢文件**：无论中途跳过、按 `q` 提前结束还是出现异常，程序收尾都会把**尚未提交的剩余原暂存文件重新恢复回暂存区**（`git reset HEAD` 只重置索引，不丢工作区内容，随后重新 `git add` 剩余文件），并提示 `⚠️ N 个文件未提交，已恢复到暂存区`。

分组方案选择界面真实渲染片段（多平台 PTY 测试捕获，已选中第 3 个平台 GammaAI 方案的精简统计预览）：

```text
  链路状态  3/3 完成 · 最快 AlphaAI 0.12s · 成功 3 个 · 失败 0 个
   🥇  AlphaAI  alpha-model-1             200   0.12s
   🥈  BetaAI   beta-model-2              200   0.15s
❯  🥉  GammaAI  gamma-model-3             200   0.30s

  📋 AI 建议的提交分组方案

  │  1/3   ✨ feat: 登录功能新增
  │   └─ 本分组：1 个文件，约 1 行变更（+1 / -0）

  │  2/3   🐛 fix: 分页空数组修复
  │   └─ 本分组：1 个文件，约 1 行变更（+1 / -0）

  │  3/3   📝 docs: 指南文档更新
  │   └─ 本分组：1 个文件，约 3 行变更（+3 / -0）

  共 3 组

  是否采用当前平台的分组方案？
Y 采用此方案 · N 取消 · Q 退出 · R 重新分组 · V 查看全文                                     ↑/↓ 切换平台 · Tab 切按钮
```

每组确认页（顶部组号标签 + 多平台提交信息候选）真实片段：

```text
  第 1/3 组：✨ feat: 登录功能新增
  链路状态  2/2 完成 · 最快 MsgAlpha 0.09s · 成功 2 个 · 失败 0 个
❯  🥇  MsgAlpha  msg-model-1               200   0.09s
   🥈  MsgBeta   msg-model-2               200   0.10s
  AI 生成提交信息（MsgAlpha）

  ✨ feat: 登录功能新增
  确认提交？
Y 确认(当前平台) · N 取消 · Q 退出 · R 重新生成 · E 编辑 · V 查看                            ↑/↓ 切换平台 · Tab 切按钮
```

非 TTY 回退时仍会打印的单方案分组预览（`renderGroupPlan` 真实函数渲染，示例数据）：

```text
  📋 AI 建议的提交分组方案

  │  1/2   ✨ feat: 新增用户登录功能
  │   ├─ src/auth/login.tsx
  │   └─ src/auth/form.ts

  │  2/2   🐛 fix: 修复分页查询返回空数组的问题
  │   └─ src/api/page.ts

  共 2 组
```

### 6. 超大 diff 自动分批处理

当暂存区 diff 估算 token 数超过 `ai.batching.thresholdTokens`（默认 `24000`）时自动进入分批模式：

1. 先省略压缩文件、锁文件（如 `*.min.js`、`pnpm-lock.yaml` 等）的 diff 正文，避免无效内容撑大上下文；
2. 按文件 / hunk 安全拆成多个 chunk（单块上限 `maxChunkTokens`，默认 `8000`），以 `chunkConcurrency`（默认 `2`）并发为每个 chunk 生成结构化摘要；
3. 普通模式把 chunk 摘要汇总成一条提交信息；分组模式让 AI 按 chunk 归纳分组再映射回具体文件清单。分组分批汇总同样支持多平台分组方案选择与失败原因查看（不再只留最快平台一条）：链路块显示全部平台完成度与 403/超时等原始错误，可切换不同平台方案或查看原文，首平台方案解析失败时自动回退到首个有效候选方案。

整个过程自动进行。分组预览与非 TTY/查看器口径：TTY 主预览每组只显示标题与变更统计行（文件全单按 `V` 查看），非 TTY 的 `renderGroupPlan` 预览每组最多展示 8 个文件、其余以数量提示。

### 7. 快捷语法 — `@` 规则（作用于提交信息文本）

`@` 规则用来把一段紧凑文本自动展开成标准 `emoji type: 描述` 加正文。**它不通过命令行位置参数传入**——`git agm` 只识别 `-g`/`--group` 和 `-r`/`--raw` 两个 flag，像 `git agm @d ...` 这样写在命令行后面的文字不会被当作提交内容。

正确的使用方式有两种：
- 在 `git agm` 确认页按 **`e`** 打开编辑器，输入 `@d 修复登录超时 @t bug @z 1234` 后保存退出，回到确认页按 `y` 提交时会自动展开；
- 自定义 AI 解析器或 AI 输出文本里直接带有 `@d ...`，最终提交前也会自动展开（`--raw` 模式同样会展开后校验）。

| 标记 | 作用 | 默认值/展开结果 |
| --- | --- | --- |
| `@d` | 描述（**必填**，且必须带 `@d` 后空白内容才会被识别） | `emoji type: <描述>` |
| `@t` | type 简写（如 `@t bug` → `fix`） | 省略时按 `inferRules` 关键词推断，再回落 `defaultType`（默认 `chore`） |
| `@z` | 编号引用标记 | 默认前缀 `Ref: ZENTAO-`，如 `@z 1234` → 正文行 `Ref: ZENTAO-1234`（可用 `ruleEngine.i18n` 改前缀） |
| `@r` | **备注**（不是 issue 号） | 中文环境 `备注: <内容>`，英文环境 `Note: <内容>`（由 `LC_ALL`/`LC_MESSAGES`/`LANG` 是否 `zh` 开头决定） |

例如编辑器里输入（中文环境）：

```text
@d 修复登录超时状态未清理 @t bug @z 1234 @r 需要回归登录页
```

确认后实际提交的信息：

```text
🐛 fix: 修复登录超时状态未清理

Ref: ZENTAO-1234
备注: 需要回归登录页
```

---

## 界面一览（真实渲染示意）

以下文本块由临时脚本调用真实的 `AiCandidatePickerApp`（Ink 组件）在 100 列终端宽度下渲染后去掉颜色码得到，展示**界面排版结构**（标注“示意输出（示例数据）”；原界面中选中行整行是蓝底白字高亮，动作按钮高亮项是青色加粗；CLI 实际运行时彩虹 banner 与 `📊 本次待提交` 摘要先在确认页之前打印，banner 不在确认页内重复；预览标题 `AI 生成提交信息（<平台名>）` 的平台名为绿色）。

选中第一个已完成平台（`🥇`）时（示意输出（示例数据））：

```text
  5 files changed, 180 insertions(+), 24 deletions(-)

  链路状态  3/4 完成 · 最快 百炼平台 4.82s · 成功 2 个 · 失败 1 个
❯  🥇  百炼平台     qwen3-coder-flash         200   4.82s
   🥈  本地 OMLX    Qwen3-30B-A3B             200   6.35s
   ◌   本地 Ollama  qwen2.5-coder:14b         …     检测中
   ✗   公司网关     gpt-4o                    403   0.81s

  AI 生成提交信息（百炼平台）

  ✨ feat: 新增提交信息流式预览

  - 确认页支持按平台实时展示生成进度
  - 慢平台返回后不抢占当前选中焦点

  确认提交？
Y 确认(当前平台) · N 取消 · Q 退出 · R 重新生成 · E 编辑 · V 查看        ↑/↓ 切换平台 · Tab 切按钮
```

选中正在流式生成的平台（`◌`，此处 `2/3 完成` 里的 `2` 是已结束非 pending 的平台数，含已失败的 403 行）时（示意输出（示例数据））：

```text
  5 files changed, 180 insertions(+), 24 deletions(-)

  链路状态  2/3 完成 · 最快 百炼平台 4.82s · 成功 1 个 · 失败 1 个
   🥇  百炼平台   qwen3-coder-flash         200   4.82s
❯  ◌   本地 vLLM  Qwen2.5-Coder-32B         …     检测中
   ✗   公司网关   gpt-4o                    403   0.81s

  AI 生成提交信息

  fix: 修复登录超时后 loading 状态未重置

  - 统一在请求结束清理标记
  - 补充超时重试入口
  实时生成中 · 完成后自动替换为正式提交信息（生成期间不可按 Y 提交）

  确认提交？
Y 确认(当前平台) · N 取消 · Q 退出 · R 重新生成 · E 编辑 · V 查看        ↑/↓ 切换平台 · Tab 切按钮
```

`git lna` 多选界面（真实 inquirer checkbox，宽终端下英文提示在同一行）：

```text
? 未暂存的文件（空格选中/取消，Enter 确认暂存；Ctrl+C 退出） (Press <space> to select, <a> to toggle all, <i> to invert selection, and <enter> to proceed)
❯◯ [修改] src/ai/orchestration/race.ts
 ◯ [新增] src/cli/stream-preview.ts
 ◯ [未跟踪] README.release.md
```

在非 TTY 环境（stdout 不是交互终端）下，`git agm` 会退化为顺序打印无框链路状态报告 + 打字机预览 + `? 确认提交？` 单键输入（支持 `y`/`n`/`q`/`r`/`e`，没有 `v` 查看器）。

---

## 非交互 `--raw` 模式（供脚本 / AI 调用）

想让其它程序或 Agent 直接拿到 commit message，而不让它弹确认页、也不让它自动 `git commit`：

```bash
message=$(git agm --raw)
# 或 git agm -r
```

- stdout 只输出最终校验通过的 commit message（末尾一个换行），不含交互提示、边框或 ANSI 颜色码；
- 变更统计摘要 `📊 本次待提交：...` 写到 **stderr**（所以不要加 `2>&1`，否则会把摘要混进 stdout）；
- 内部会做 `@` 规则展开和首行格式校验，但**不执行 `git commit`**（因此不触发 commit hooks，是否提交由你的脚本决定）；
- 同时传 `-r -g` 时 `--raw` 优先，按非交互 raw 模式执行；未知 `--flag` 只在 stderr 打警告，不中断执行。

---

## 典型使用场景

**场景一：日常小改动，精挑细选再提交**
> 改了十几个文件，只想提交其中一部分。`git lna` 空格勾出目标文件回车暂存，再 `git agm` 生成信息、`y` 提交，全程不碰 `git add .`。

**场景二：一家 AI 快但不稳，多家一起竞速**
> 配置云端平台 + 本地 vLLM/Ollama 多个 provider，谁先出好结果先用谁。本地模型慢也没关系：你可以先审云端候选，等本地结果出来后在列表里按 `↑`/`↓` 切换对比。

**场景三：大功能一次改了 15 个文件，拆成 3 个干净提交**
> `git agm -g` 让 AI 按登录、分页、测试拆成 3 组。在统一选择界面用 `↑/↓` 对比不同平台的分组方案、`V` 看全文，`Y` 采用后逐组审核 message（每组也可切平台候选），不合适就 `e` 改完再提交；中途按 `q` 结束，没提交完的文件也会自动回到暂存区。

**场景四：紧急 hotfix，没时间想文案**
> 先 `git add` 相关文件，跑 `git agm` 按 `y` 确认；也可以先 `git agm --raw` 拿到纯净 message 预览给你自己的脚本使用（raw 模式本身不提交）。

**场景五：手写规则标记快速格式化**
> 在确认页按 `e` 进编辑器，把首行替换成 `@d 修复登录失败 @t bug`，保存回到确认页按 `y`，自动展开成 `🐛 fix: 修复登录失败`。

---

## 配置简单（JSONC）

配置采用 **JSONC**（支持 `//` 注释与尾逗号），按以下顺序找到第一个可读且解析成功的文件后生效（不会在多个文件之间叠加）：

1. **项目级**：Git 仓库根目录的 `.smart-commit.jsonc`（在子目录里执行命令也会找到仓库根）
2. **用户级**：`~/.smart-git/.smart-commit.jsonc`
3. **内置默认**：都没有时使用内置默认配置

最快的起步方式是在仓库里执行一次 `git agm-init` 生成带注释的模板。

一个常用的多 provider 配置示例：

```jsonc
{
  "commitlint": {
    "types": ["feat", "fix", "docs", "refactor", "test", "chore"]
  },
  "ai": {
    // 风格层提示词：调整语言/口吻/详略；JSON 输出格式契约由内置解析器自动追加
    "systemPrompt": "You write Git commit messages. Subject 和 body 使用简洁简体中文，body 最多 3 条要点。",
    "streamPreview": true,
    "race": { "enabled": true, "timeoutMs": 120000 },
    "providers": [
      {
        "id": "bailian",
        "desc": "阿里云百炼",
        "type": "openaiCompat",
        "baseUrl": "https://dashscope.aliyuncs.com/compatible-mode",
        "apiKeyEnv": "DASHSCOPE_API_KEY",
        "model": "qwen3-coder-flash",
        "enabled": true
      },
      {
        "id": "local-vllm",
        "desc": "本地 vLLM",
        "type": "openaiCompat",
        "baseUrl": "http://127.0.0.1:8000",
        "apiKeyEnv": "SMART_GIT_LOCAL_AI_KEY",
        "model": "Qwen2.5-Coder-32B",
        "enabled": true
      }
    ]
  }
}
```

**provider 常用字段与注意事项**：
- `type` 支持：`openaiCompat`（或 `openai`）、`ollama`、`anthropicCompat`（或 `anthropic`）、`claudeCli`、`cli`（本地 headless CLI）。
- 配置里被保留的字段是 `id`、`desc`、`type`、`baseUrl`、`apiKeyEnv`、`model`、`authMode`、`enabled`、`jsonMode`、`adapter`、`cliOptions`（以及顶层 `sandbox`/`maxTurns`/`reasoningEffort`/`maxModelSteps` 兼容项）。`jsonMode` 默认 `false`，只对 HTTP provider 生效，**不适用于 `type: 'cli'`**。
- `enabled: false` 的项会被过滤掉不调用；`ai.race.timeoutMs` 默认 `120000` ms（对 CLI 同样生效，超时 kill 子进程）。
- **API Key 取值顺序：Keychain 优先，环境变量兜底**：HTTP provider 配置 `apiKeyEnv: "变量名"`（如 `"AI_KIMI_API_KEY"`、`"DASHSCOPE_API_KEY"`）后，Keychain 查询约定为 `service = "ai-api-key-service"`、`account = apiKeyEnv`（label 若作说明统一写 `ai-api-key-service: <account>`；`src/infra/keychain.ts` 只读 `/usr/bin/security find-generic-password`，无 shell 拼接、3s 超时、非 macOS 直接跳过、miss/取消/异常静默回退、进程内缓存命中与 miss 且绝不把 secret 写进错误/日志）。完整优先级：程序内直传 `provider.apiKey`（配置文件里的 `apiKey` 会被 loader 白名单丢弃，JSONC 请写 `apiKeyEnv`）→ Keychain（account=apiKeyEnv）→ `process.env[apiKeyEnv]` → 空串（无 key 时不发 `Authorization` 头或按原有路径报缺 key 错误，不额外兜底）。Agnes 配 `AI_AGNES_API_KEY` 候选为 `['AI_AGNES_API_KEY', 'AGNES_API_KEY', 'AGENS_API_KEY']`（配 `AGNES_API_KEY` / `AGENS_API_KEY` 也向前兼容归一到该序列）统一「先全部候选 Keychain、再全部候选 env」，避免旧名 Keychain 输给新名 env；`ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN` 兜底及空 providers 的 Anthropic 回退判断同样走该顺序。**本地 `cli` provider 默认可不配 `apiKeyEnv`**（用 CLI 自身登录态并继承 `process.env`），需要时用 `apiKeyEnv` 做定向注入（见下）。

### 本地 headless CLI（`type: 'cli'`）配置示例

把 `type` 设为 `cli`、用 `adapter` 指定 CLI 类型即可像 HTTP provider 一样放进 `ai.providers` 参与多平台竞速。各 `adapter` 一段示例：

```jsonc
{
  "ai": {
    "streamPreview": true,
    "race": { "enabled": true, "timeoutMs": 120000 },
    "providers": [
      {
        // codex：codex exec --json --output-last-message <tmp> --sandbox read-only（prompt 走 stdin）
        "id": "Codex CLI",
        "desc": "Codex CLI",
        "type": "cli",
        "adapter": "codex",
        "model": "",
        "enabled": true,
        "cliOptions": { "sandbox": "read-only" }
      },
      {
        // grok：grok -p <prompt> --output-format json --no-alt-screen --no-memory（默认不传 --max-turns，CLI 自适应；home 配置已默认启用）
        "id": "grok",
        "desc": "Grok Build",
        "type": "cli",
        "adapter": "grok",
        "model": "",
        "enabled": true,
        "cliOptions": {}
      },
      {
        // muse：muse exec --json --prompt-file <tmp> [--model ...] [--max-model-steps ...]
        // 需先 muse login 或设置 META_API_KEY；未登录时保持 enabled: false，登录后改 true 即可启用
        "id": "muse",
        "desc": "Muse Code",
        "type": "cli",
        "adapter": "muse",
        "model": "",
        "enabled": false,
        "cliOptions": { "reasoningEffort": "medium" }
      },
      {
        // claude：claude -p <prompt> --print（也可用旧 type: 'claudeCli'）
        "id": "claude",
        "desc": "Claude Code",
        "type": "cli",
        "adapter": "claude",
        "model": "",
        "enabled": true,
        "cliOptions": {}
      }
    ]
  }
}
```

- **`id`、`desc`、`model` 的含义**：`id` 是 provider 标识（可写 `'Codex CLI'`，带空格也原样透传），`desc`（Description）是链路状态与 footer 显示名（如 `Codex CLI`，优先于 `id` 展示，为空才回退 `id`）。`model` 留空 `""`、`"default"` 或 `"auto"`（大小写不敏感）都表示使用 CLI 默认模型——不会给 CLI 传 `--model default`，footer 统一显示 `[由 Codex CLI 生成 · 模型：Default · 耗时：X.XXs]`；填 `"gpt-5-codex"` 等具体模型 id 才传 `--model <model>` 并显示该模型名。
- **二进制路径覆盖**：`cliOptions.command` 可指定 CLI 可执行文件绝对路径（默认 PATH 里的 `codex`/`grok`/`muse`/`claude`）；`claude` adapter 也兼容 `SMART_GIT_CLAUDE_BIN` 环境变量。`custom` adapter 用 `cliOptions: { "command": "/path/to/bin", "args": ["..."] }` 直接 spawn，prompt 写 stdin（`custom` 也仅在规范化 `model` 非空时追加 `--model`）。
- **Muse 输出解析与登录前提**：muse 适配器按 MSP JSON-RPC JSONL 结构解析——正文取 `params.text`（`model/completed`）或 `params.item.text`（`item/completed`），排除 user/reasoning/thinking 项，取不到回退原始 stdout；usage 由 `normalizeMuseUsage` 归一 `model/completed` 的 `usage`（`inputTokens`/`outputTokens`）与 `session/tokenUsage` 的 `TokenUsage`（`cachedTokens` 缺省回退 `cacheReadTokens`、`cacheWriteTokens`、`reasoningTokens`）并经 `normalizeOpenAIUsage` 上报一次。`cliOptions.provider`/`cliOptions.baseUrl` 分别透传 `--provider`/`--base-url`（不传则用 CLI 默认 `meta`）。Muse 必须完成 `muse login` 或配置 `META_API_KEY` 才能真用，未登录（报 `missing meta credentials`）时务必设 `enabled: false`；当前 `~/.smart-git/.smart-commit.jsonc` 中 grok 已启用（`id: grok`, `desc: Grok Build`），muse 已预置但默认 `enabled: false`。
- **CLI 可选 `apiKeyEnv` 定向注入**：给 `cli` provider 配非空 `apiKeyEnv`（顶层或 `cliOptions.apiKeyEnv`）时，它同时作为 Keychain account 和目标子进程 env 名，按「Keychain → process.env」解析，有值则只向该子进程 `extraEnv` 注入 `{ [apiKeyEnv]: value }`（不写回 `process.env`；子进程合并 `{ ...process.env, ...extraEnv, 保护变量 }`，`PAGER=cat`/`GIT_TERMINAL_PROMPT=0` 等保护变量不会被覆盖），不配置则不查 Keychain 注入、保持登录态现状。白名单：`codex` 仅 `CODEX_API_KEY`，`grok` 仅 `XAI_API_KEY`，`muse` 仅 `META_API_KEY`，`claude` 仅 `ANTHROPIC_API_KEY`/`ANTHROPIC_AUTH_TOKEN`/`CLAUDE_CODE_OAUTH_TOKEN`，`custom` 允许任意显式 `apiKeyEnv`（其它拼写在启动前报错并列支持项）。示例（纯配置示例，不写 Keychain；`enabled: false` 表示按需启用）：
  ```jsonc
  { "id": "grok-apikey", "type": "cli", "adapter": "grok", "model": "", "enabled": false, "apiKeyEnv": "XAI_API_KEY", "cliOptions": {} }
  ```
- **安全推荐参数**：codex 保持 `sandbox: "read-only"`；grok `maxTurns` **默认不限制轮次（不传 `--max-turns`），让 CLI 自适应**，如需限制可在 `cliOptions.maxTurns` 显式设置（`maxTurns: 1` 会在生成带 diff 的场景触发 `max turns reached`，不建议用于生成场景）；muse 显式设置 `maxModelSteps` 上限。子进程自动带 `GIT_TERMINAL_PROMPT=0` 与 `PAGER=cat` 等环境变量，避免打开 pager 或卡在交互式凭证输入。
- **`jsonMode` 不适用 CLI**：输出 JSON 契约由 system prompt 自动附加，CLI 返回文本会统一去代码围栏/思考块并校验非空，再交给现有提交格式解析。
- **`streamPreview` 支持基础快照**：开启 `ai.streamPreview`（默认 true）时，CLI 会按约 40ms 节流推送累计原始 stdout 快照（grok 此时附加 `--include-partial-messages`），完成后替换为正式提交信息；纯文本 CLI 输出预览更干净，JSON/JSONL 包装的中间态可能显示原始片段。设 `ai.streamPreview: false` 可关闭。
- **故障排查**：报错信息会带 `命令`、`args` 和 `stderr` 摘要（截断预览 2000 字符，不打印 token）。`ENOENT` 说明命令不在 PATH（装 CLI 或写 `cliOptions.command` 绝对路径）；未登录/额度报错先在终端单独跑通该 CLI 登录；`请求超时` 可调大 `ai.race.timeoutMs` 并检查 CLI 是否卡在交互确认；非 0 退出或参数错误用对应 CLI 的 `--help` 核对本机版本参数名。
- **`ai.systemPrompt` 是风格层**：它调整语言与详略；内置 Node 解析器会自动在末尾追加固定的 JSON 输出契约（`{ type, subject, body }`），所以自定义 `systemPrompt` 时不用自己写 JSON 格式要求，也不怕破坏解析。若使用自定义 `ai.command` 外部解析器，传给它的就是风格层原文，输出格式由你自己的脚本保证。
- **`ai.systemPrompt` 提示**：内置提示词默认要求简体中文 `subject` 与 `body`；想英文提交或团队特定风格，改写 `ai.systemPrompt` 即可。

常用配置默认值速览：

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `ai.race.enabled` | `true` | 多 provider 并发竞速；设 `false` 按顺序串行尝试 |
| `ai.race.timeoutMs` | `120000` | 单次 AI 请求超时（毫秒） |
| `ai.streamPreview` | `true` | `openaiCompat`/`openai` HTTP 流式 + `type: cli` 原始快照主路径预览 |
| `ai.batching.thresholdTokens` | `24000` | 超过该估算 token 数进入分批摘要 |
| `ai.batching.maxChunkTokens` | `8000` | 分批单块 token 上限 |
| `ai.batching.chunkConcurrency` | `2` | 分块摘要并发数 |
| `ai.batching.requestTimeoutMs` | `600000` | 分批摘要/汇总请求超时（毫秒） |

> 小提示：如果你的配置文件里完全不写 `ai.providers`（或写空数组），会默认带上内置的百炼 provider（读 `DASHSCOPE_API_KEY`）；想完全只靠 `ANTHROPIC_API_KEY` 或 `SMART_GIT_USE_CLAUDE_CLI=1` 环境兜底，需要让最终 `ai.providers` 列表为空（例如把列表项全部设为 `enabled: false`）或显式写你自己的 `ai.providers` 列表。

---

## 系统要求

- **Node.js `>= 24`**（运行全局包或源码脚本都需要；构建 target 同为 `node24`）
- **Git**（任何近期版本）
- **pnpm**（安装与升级推荐；包管理统一使用 pnpm）
- **macOS / Linux / Windows WSL**

---

## 快速开始（安装与使用）

包发布在 GitHub Packages（`@wxyy-org/smart-git`），推荐**显式指定版本号**安装，避免 `@latest` 索引延迟（刚发布后 `@latest` 可能要几分钟才更新到最新版本）：

```bash
# 1. 全局安装（把 <version> 换成目标版本号，例如 2026.7.6-1 仅为格式示例）
pnpm add -g @wxyy-org/smart-git@<version> --config.@wxyy-org:registry=https://npm.pkg.github.com

# 或者不介意索引延迟时直接装 @latest：
pnpm add -g @wxyy-org/smart-git@latest --config.@wxyy-org:registry=https://npm.pkg.github.com

# 2.（可选）在目标 Git 仓库初始化配置文件（已有配置不会覆盖，会自动把配置加入 .gitignore）
cd /path/to/your-git-repo
git agm-init

# 3. 在仓库里日常使用
git lna          # 交互式选择要暂存的文件
git agm          # AI 生成提交信息，确认后提交（git aigcm 同效）
git agm -g       # 分组模式：AI 拆分多个提交
```

**遇到 GPR 401 / 403？**

GitHub Packages 对未认证请求或受限包拉取较严格。请到 [GitHub Settings → Tokens](https://github.com/settings/tokens) 生成 **Classic PAT 并勾选 `read:packages`**（若组织开启 SSO，记得在 token 页面点击 **Configure SSO** 授权组织；安装只需要 `read:packages`）。然后任选一种方式：

```bash
# 方式 1：安装命令临时带 token（不写入 ~/.npmrc）
pnpm add -g @wxyy-org/smart-git@<version> \
  --config.@wxyy-org:registry=https://npm.pkg.github.com \
  --config.//npm.pkg.github.com/:_authToken=<你的read:packages-token>

# 方式 2：在 ~/.npmrc 配置一次后，之后直接用普通 pnpm add/update：
# @wxyy-org:registry=https://npm.pkg.github.com
# //npm.pkg.github.com/:_authToken=<你的read:packages-token>
```

**升级与卸载**：

```bash
pnpm update -g @wxyy-org/smart-git
pnpm remove -g @wxyy-org/smart-git
```

> 如果你安装时用的是临时 `--config.@wxyy-org:registry=...` 而没有写 `~/.npmrc`，`pnpm update -g` 可能找不到私有 registry；升级时直接拿新版本号重跑上面的 `pnpm add -g` 命令即可。

**从源码使用（有源码仓库访问权限时）**：

包构建后的 bin 在 `dist/*.mjs`，源码 `bin/` 下的 `.ts` 文件不能直接加进 PATH 当 `git-lna` 用。在源码仓执行 `pnpm install && pnpm build` 后，可用 `pnpm link --global`（或 `pnpm add -g .`）链接出 `git lna`/`git agm`；也可在目标 Git 仓目录直接运行 `node --experimental-strip-types <源码仓路径>/bin/git-aigcm.ts`。

---

## 常见问题与故障排查

| 现象 | 怎么解决 |
| --- | --- |
| 按了 `y`（或 `Y`）没反应 | 你当前选中的行是 `◌` 生成中或 `✗` 失败平台：按 `↑`/`↓` 切到状态为 `200`、带名次徽标的已完成行再按 `y`。另外 `Enter` 执行的是底部高亮按钮，先看高亮停在哪 |
| 提交信息在屏幕上没显示全 | 终端高度不够预览被折叠了：按 `V`（`v`）进入只读查看器看全文（`Esc` 返回），或按 `e` 进编辑器看全文 |
| 某个平台报错（如 `model_not_found`、403、401） | 选中那条 `✗` 行，下方预览区会显示网关返回的**原始报错原文**（按 `V` 可完整翻看）。按原文检查：模型名是否在该网关存在、额度是否用完、token 是否有权限、`baseUrl` 是否正确；原始报错不会被工具翻译改写 |
| 安装 / 升级时 `401` 或 `403` | 检查 PAT 是否勾了 **`read:packages`**、是否完成 SSO 授权；或改用 `--config.//npm.pkg.github.com/:_authToken=...` 参数安装 |
| 运行后立刻退出（exit 1）且屏幕没提示 | 当前目录不在 Git 仓库里（非 Git 目录入口直接 exit 1），先 `cd` 进你的仓库 |
| `⚠️ 暂存区为空，请先执行 git add` | 先 `git add` 文件或用 `git lna` 勾选暂存 |
| `AI 链路全部失败` / 调用超时 | 检查 `apiKeyEnv` 对应环境变量有没有在当前 shell `export`、模型名是否正确、本地网关（如 Ollama/vLLM）是否在运行；可在列表里看每个平台的 HTTP 状态或 `ERR` 与原始错误 |
| 本地 `cli` provider 报 `ENOENT`、未登录、超时或退出码非 0 | CLI 失败预览下方直接展示从 stderr/stdout 提取的具体错误首行（支持纯文本错误行、JSONL `error`/`turn.failed`、JSON-RPC `error.message`、MSP failed `params.message`，去 ANSI/进度行并脱敏密钥与 `-p` prompt），通用退出码保留为次行次要信息（无有效输出时才回退到退出码首行）；按 `V` 查看完整 `命令`、脱敏 `args` 与输出摘要。`ENOENT`：命令不在 PATH，安装对应 CLI 或写 `cliOptions.command` 绝对路径；未登录/配额：先在终端单独登录该 CLI（或给对应 CLI 配允许的 `apiKeyEnv` 定向注入）；超时或 `max turns reached`：grok 默认不传 `--max-turns`（勿配置 `maxTurns: 1`），超时再调大 `ai.race.timeoutMs` 并核对 `sandbox: read-only` 与 `maxModelSteps`；参数错误用 CLI `--help` 核对当前版本参数 |
| `git agm --raw` 结果里混了别的文字 | 不要用 `message=$(git agm --raw 2>&1)` 把 stderr 合并进来；只取 stdout，stderr 留给终端看 |
| `git agm-init` 提示「已存在 .smart-commit.jsonc，跳过生成」 | 这是防覆盖保护，你的配置不会被改掉；想换模板可手动改名备份后重新运行 |
| 提交被 hooks 拦下 | 工具默认执行正常 `git commit`（不加 `--no-verify`），hooks 报错会直接透出；请按 hook 提示修复后重试 |

---

## 安全与隐私

- **API Key 推荐走 Keychain 或环境变量**：配置文件里只写 `apiKeyEnv` 变量名（如 `"apiKeyEnv": "DASHSCOPE_API_KEY"`），运行时按「Keychain（service=`ai-api-key-service`、account=apiKeyEnv）→ 环境变量」顺序读取；配置加载本身不透传 `apiKey` 明文字段。发版用 GPR token 则由使用者在 `~/.npmrc` 自行保管。
- **操作日志只存本地**：每次调用把输入摘要、AI 结果与确认动作写到 `~/.smart-git/logs/` 下的本地日志文件（默认 `~/.smart-git/logs/{{date}}.log`），方便排查和复原，**不上传到任何工具自己的服务器**（AI 请求本身只会发给你配置的 provider 接口）。
- **权限收紧与容错**：日志目录权限 `0700`、日志文件权限 `0600`（仅本人可读）；日志写入失败会被静默忽略，绝不会因此拖垮或中断提交。
- **可按需收紧或关闭**：
  - `logging.includePatch: false`：日志里的 `ai-context` 不再记录 diff patch 正文；
  - `logging.format: "jsonl"`：改用单行 JSON 格式便于程序解析（默认是 `"text"` 人读格式）；
  - 临时完全关闭（操作日志与 AI 用量日志一起关闭）：`SMART_GIT_LOG=0 git agm`（或在配置里设 `logging.enabled: false`）。

---

## 版本分发与包内容说明

- **包与仓库的关系**：npm 包名 `@wxyy-org/smart-git`，只发布在 **GitHub Packages**（`https://npm.pkg.github.com`）。源码维护仓是 `wxyy-org/smart-git`（`package.json` 的 `repository`/`homepage` 指向它），而你现在所在/查看的 `wxyy-org/smart-git-release` 是**公开说明仓**，主要用于展示介绍文档；完整功能包通过上面的 GPR 命令安装即可使用。
- **版本号规则**：`YYYY.M.D-N`（CalVer 日期 + 当日序号）——按 `Asia/Shanghai` 时区取年月日（月日不补零），当天序号从 `0` 开始递增（如 `2026.7.6-1` 仅作格式示例），对应 git tag 同名、不带 `v` 前缀。
- **安装包里有什么**：发布 tarball 只含 4 个打包压缩后的可运行产物 `dist/git-lna.mjs`、`dist/git-aigcm.mjs`（同时供 `git agm` / `git aigcm`）、`dist/git-agm-init.mjs`、`dist/ai-runner.mjs`，以及 `package.json`、`README.md`（若仓库有 `LICENSE` 也一并带上）；不含 `src/`、`bin/` 源码与 sourcemap（`.map`）文件，运行时依赖按 `package.json` 的 `dependencies` 由 pnpm 自动安装。

*Smart Git — 让提交像呼吸一样自然。*
