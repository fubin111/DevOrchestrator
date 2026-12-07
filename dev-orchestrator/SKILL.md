---
name: dev-orchestrator
description: 自举式整合开发技能包。当用户执行新功能开发、新增修改或迭代功能任务时调用；自动解析并安装缺失的依赖技能，按方案调研、规划、多工程师 agent 并行开发、漏洞检测与真实流程验收的闭环完成交付。不要用于纯问答、查询或无代码改动的任务。
---

# 开发任务整合编排器（Dev Orchestrator）

收到开发任务（新功能、新增修改、迭代）后按以下闭环执行。每个阶段必须产出可检查的工件。

## 依赖技能固有形态（来自上游仓库，与环境无关）

下表描述各依赖的固有性质，任何环境通用。**当前环境有没有装、装在哪、版本如何，一律由阶段 0 动态探测得出，不得按本表下结论。**

| 名称 | 固有形态（上游仓库核实） | 任何环境下的正确用法 |
|------|--------------------------|----------------------|
| `superpowers-main`（obra/superpowers） | 完整开发方法论仓库；顶层 SKILL.md 只是 README，**可执行内容在仓库的 skills/ 子目录**（brainstorming、writing-plans、subagent-driven-development、test-driven-development 等） | 按阶段 0 解析出的实际路径 Read 子技能 SKILL.md 并照做；子技能未注册为可调用技能，不能经 Skill 工具调用 |
| `orca-main`（stablyai/orca） | Orca IDE 的产品 README，不提供可在任意环境直接调用的编排 API | 只借用其编排模型（协调者拆分 → 并行 worker → 回收评审），用当前环境的 Agent 工具落地；无论环境是否装有 orca CLI 都不依赖它，禁止编造 orca 命令 |
| `claude-bughunter-main`（elementalsouls/Claude-BugHunter） | 85 个 hunt-* 技能的授权安全测试包；其 README 明确要求对自有代码用**防御性审查**框架 | 按本次变更的漏洞类别 Read 对应 hunt-* 文件执行检测 |
| `CLI-Anything-main`（HKUDS/CLI-Anything） | 70+ 个 per-app CLI harness 技能 + 任意软件 CLI 生成器；运行时管理工具为 CLI-Hub（`pip install cli-anything-hub`） | 三级取用：阶段 0 已解析的本地 per-app 技能 → CLI-Hub 安装现成 harness → 用生成器为该软件生成 CLI |
| `aihero-skills-main`（mattpocock/skills） | 工程实践技能集；顶层 SKILL.md 是 README，**可执行内容在仓库 skills/ 子目录**：盘问原语 `grilling`（把需求问到设计树每个分支都有结论的可复用访谈法）、`grill-with-docs`（盘问同时沉淀 GLOSSARY.md 共享语言与 ADR） | 阶段 1 需求盘问按 grilling 方法执行；本地只有 README 版时按 dependencies.md 从 GitHub 取全仓库子技能（Glob `**/skills/productivity/grilling/SKILL.md` 定位），取不到按内置盘问纪律降级 |
| REA（mcp_rea_*） | 二进制/进程/Web 逆向与行为分析 MCP 工具族，由宿主产品提供；Web/JS 分析与页面行为验证能力均由其覆盖（Web 分析工具 + browser 实操），不再依赖 JSHOOK | ToolSearch 检索加载后经 DeferExecuteTool 调用；宿主产品未提供时按降级策略处理 |
| `rea-main`（morluto/rea v7.0.0） | REA 官方技能仓库（MIT）；`reverse-engineer-anything` 是方法论文档（v63）：适用判据、连接恢复阶梯、证据纪律、各平台 references（native/Electron/安卓/固件）；**装技能不注册 MCP server**，工具层由宿主 mcp_rea_* 提供 | 阶段 2 执行 REA 分析前 Read 该 SKILL.md（头部判据 + 按需读 references 小节），按其对已连接 server 实际工具清单操作；安装与解包方式见 dependencies.md |
| `craft-anything`（storytold/craft-anything） | 纯 Rust 逆向研究引擎（MIT OR Apache-2.0），311 个工具/17 个 toolset，覆盖 native、.NET、Java、Android、Apple、Electron/JS、网站、固件、抓包、数据库、游戏文件；每个工具同时是 CLI 子命令与 MCP 工具；默认净室模式只做外部观察，`--deep` 才读内部；**仓库不是 SKILL.md 技能包**，按 CLI/MCP 使用 | `craft-anything-cli commands` 按 toolset 查工具 → `craft-anything-cli mcp` 接入 MCP，或直接 `craft-anything-cli <id 连字符>` 调用；结论带置信度/覆盖范围/局限，大结果用 `core_evidence_browse` 分页；需读代码/文件/JS 源码时显式 `--deep` |

依赖来源与安装细节见 [references/dependencies.md](references/dependencies.md)。

## 阶段 0 — 自举：依赖解析与安装

任何人拿到本技能包即可使用。首次执行时先完成依赖解析（[references/dependencies.md](references/dependencies.md)）：

1. 按 dependencies.md 第 2 节的顺序探测技能根目录（`.trae-cn/skills/` → `.claude/skills/` → `.agents/skills/` → 项目 `.trae/skills/`），用 Glob 定位每个依赖的 SKILL.md 实际路径，记录到规划文档，本任务内复用。craft-anything 无 SKILL.md，改为探测 `craft-anything-cli` 可执行文件并登记其路径与版本。登记表必须含三列：**来源（GitHub 仓库或本地 zip 路径）、版本/校验时间、实际路径**——zip 归档与已装技能目录版本漂移时以实际路径为准并注明差异。
2. **缺失的依赖按 dependencies.md 第 3 节从其 GitHub 主仓库安装**（superpowers → obra/superpowers；bughunter → elementalsouls/Claude-BugHunter；CLI-Anything → HKUDS/CLI-Anything；aihero → mattpocock/skills；rea → morluto/rea；craft-anything → storytold/craft-anything；skill-creator → anthropics/skills；orca → stablyai/orca 仅作参考）。安装执行优先用 skill-creator，无则按手册人工执行下载归档 → 定位技能目录 → 校验 → 放入技能根。同名目录已存在时先问用户，不擅自覆盖。
3. 确实装不上的依赖按 dependencies.md 第 4 节降级，并在验收报告中注明降级项。
4. ToolSearch 加载 `mcp_rea` 工具族；当前宿主产品未提供时按降级策略处理。
5. **能力缺口动态获取**：任务需要的能力超出依赖清单且本地没有对应技能时（如特定框架测试、文档处理、消息推送），按 dependencies.md 第 5 节的准入标准从 GitHub 检索并安装，安装后回写登记。
6. **完备性核对（自举收尾门禁）**：逐项核对固有形态表列出的全部依赖，每项必须归入三类之一并登记——**已解析路径 / 本次安装 / 等效降级**（所有依赖均有 GitHub 来源，见完备性表；skill-creator 缺失时按第 3 节人工手册等效执行）；任何被正文引用的外部技能若三项皆无（未解析、装不上、无降级），不得进入阶段 1——先按第 5 节动态获取登记来源，或向用户索要技能包。

**技能加载预算（硬约束）**：依赖仓库的 README/SKILL.md 可能极大（如 CLI-Anything README 数万字符）。加载任何依赖技能时：① 只 Read 其 SKILL.md 的 frontmatter + 头部决策段（≤100 行）判断相关性；② references/ 子文件按需读**具体小节**（先 Grep 定位行号再 Read offset）；③ 禁止整包/全文加载进上下文；④ 大文件一律走子代理（Explore）摘要后只回收结论。违反预算的标志：单次技能加载消耗超过会话上下文的 10%。

下文提到的子技能与 hunt-* 文件，一律指阶段 0 解析出的实际路径。

## 阶段 1 — 需求澄清、确认与规划

1. 通读需求，识别涉及面：PHP 后端 / Vue 前端（vue-admin、vue-web、h5）/ pywebview 桌面端 / MySQL / 外部软件。
2. **连续提问澄清（grilling 盘问法）**：按阶段 0 解析出的 aihero `grilling/SKILL.md`（取不到时按内置纪律）对设计不明确处用 AskUserQuestion 连续追问（每轮不超过 4 个问题），覆盖目标用户与使用场景、数据流与状态变化、计费/权限影响、兼容与迁移要求、验收期望；逐分支追问直到设计树没有未决分支，已明确的不重复问。项目尚无共享语言时，盘问中同步沉淀 `GLOSSARY.md`（照 grill-with-docs 的做法），后续任务描述与命名统一使用该术语表。
3. **快速调研支撑评估**：WebSearch 检索主流与最先进方案（复杂领域用深度调研能力：宿主 deep-research-assistant 插件或按第 1 节安装的开源 deep-research，均缺失时 WebSearch 多轮检索）、WebFetch 核对 GitHub 高星项目（star/活跃度/许可证）；涉及二进制/Web 的先按阶段 2 解析。这些事实用于支撑风险/收益/所需环境的评估，贴合性评估结论随后填入规划文档。
4. **三段式需求确认单**：按 [references/requirement-confirmation.md](references/requirement-confirmation.md) 生成确认单返给用户，主需求必须分三块展示——**开发设计目标、设计的风险点、设计的收益**。风险点块必须先过一遍**攻击面清单**（[references/desktop-python-attack-surface.md](references/desktop-python-attack-surface.md) 与 Web hunt 类别，按项目类型取用）——安全左移：设计期暴露的风险比阶段 4 一次性后置检出便宜得多。确认单同时显式询问 **git 提交授权**（已授权则按阶段 3 步骤 0b 执行；未授权不提交只记变更清单）。
5. **历史问题与衍生需求分析**：用户此前提出的每个问题/要求，逐条做风险点、收益、所需环境分析并列入确认单第四节；同时基于主需求挖掘可能的衍生功能，每项附风险点、收益、需要的环境，用 AskUserQuestion 询问用户是否纳入本期支持。
6. **融合终确认**：主需求 + 已采纳的衍生需求 + 历史问题处理结论融合为最终需求清单返给用户；用户可微调修改（每次修改后同步更新确认单对应三块内容），直到用户对三大块全部确认——确认后锁定为开发基线。**微调**（范围不变）只更新确认单；**方向性大改**（目标、技术路线或涉及面变化）须重跑步骤 3 的调研并刷新受影响的规划 slot，再重新请求确认。
7. **锁定后规划**：基线未锁定不得进入开发。锁定后 Read 并遵循阶段 0 解析出的 `brainstorming/SKILL.md` 澄清设计，`writing-plans/SKILL.md` 产出计划，填入规划文档（[references/plan-template.md](references/plan-template.md)），依赖解析记录与降级情况一并登记。
8. **文档落盘路径自适应**：确认单/规划文档/验收报告的落盘位置按项目惯例探测（读项目规则文件，如 `.trae/rules/project_rules.md`；本项目惯例为 `tests/`、迁移在 `tests/migrations/`），无项目惯例时才默认 `file_mode/`。

## 阶段 2 — 解析与理解（按需）

仅当任务涉及对应对象时执行，结论落成文字供工程师 agent 直接引用：

- **桌面程序/二进制/协议**：先 Read REA 手册 `reverse-engineer-anything/SKILL.md` 的头部判据（阶段 0 解析路径，安装来源见 dependencies.md），确认属于其适用范围后按其流程与证据纪律操作：`mcp_rea_binary_overview` 总览 → `mcp_rea_trace_feature` 追踪功能 → `mcp_rea_analyze_function` / `mcp_rea_read_function_instructions` 深挖；字符串定位用 `mcp_rea_search_strings`、`mcp_rea_find_code_for_string`；连接异常按手册 `references/connection-and-recovery.md` 的恢复阶梯处理，不盲目重试。
- **Web 应用/JS 逻辑**：`mcp_rea_inspect_web_page`、`mcp_rea_analyze_javascript_application`、`mcp_rea_analyze_web_bundle`；页面行为验证用 Agent browser 实操（`browser_use` / TRAE-browseruse 技能）。
- **外部软件控制**：先在 CLI-Anything per-app 目录找对应 harness（如 pm2、wiremock、obs-studio、libreoffice、comfyui、ollama 等）Read 后照做；没有时 `pip install cli-anything-hub` 后 `cli-hub install <name>`；仍没有则 Read 生成器 SKILL.md 按其流程为该软件生成 CLI。
- **多目标证据化研究（craft-anything）**：目标为桌面程序、移动应用、游戏、网站或文件，且需要可追溯的证据链（置信度、覆盖范围、局限）时，用 craft-anything 引擎作为 REA 的补充或替代：`craft-anything-cli commands` 按 toolset 选工具 → `craft-anything-cli mcp` 接入为 MCP 工具，或直接 `craft-anything-cli <id 连字符>` 调用；默认净室模式只做外部观察，需读内部（代码/文件/JS 源码）时显式加 `--deep`；证据大结果用 `core_evidence_browse` 分页；结论登记到规划文档"解析结论"节供工程师 agent 引用。

**REA 与 craft-anything 混合使用定义（阶段 2 统一路由与证据规则）**：

- **定位分工**：REA = 宿主引擎 + 方法论/证据纪律层，强于单点深挖（功能追踪、函数反编译/调用链、连接恢复、Web bundle/JS）；craft-anything = 全平台广度研究引擎，强于 REA 未覆盖的目标类型（.NET/Java/Android/Apple/固件/抓包/数据库/游戏文件/文件格式）、结构化证据台账（置信度/覆盖/局限、分页、导出、跨版本比对）与净室观察。
- **主源路由（先定主结论源）**：每个待解析子问题必须指定唯一**主结论源**，另一来源只做复核，禁止双源各出一套结论。路由顺序：① 目标类型超出 REA 覆盖或宿主无 `mcp_rea_*` → craft-anything 为主；② 目标在 REA 覆盖内且 REA 可用 → REA 为主，craft-anything 仅在需要其独有能力（证据导出/比对、净室、格式解析）时补充；③ 两者均覆盖（native/Electron/网站）→ 默认 REA 深挖为主，craft-anything 交叉验证。
- **证据交叉验证**：影响接口/协议/数据结构/计费权限的关键结论必须双源取证（可实操验证的优先实操）；两源一致 → 采信并标"双源"；不一致 → 以可复现证据为准，仍冲突则 `core_unknown_add` 登记未决项，回阶段 1 问用户或补实验，禁止揣测。
- **证据台账统一**：craft-anything 侧用 `core_evidence_browse` 分页、`core_evidence_export` 归档；REA 侧按手册证据纪律转写；两者结论统一登记到规划文档"解析结论"节，每条标注 `来源（REA / craft-anything / 双源）` + 置信度 + 覆盖范围 + 局限。
- **不重复劳动**：REA 已完成的函数级深挖不再用 craft-anything 重跑；craft-anything 已产出的证据台账由 REA 直接引用；按"谁的主场谁做"选择工具，不对同一目标全量双跑。
- **边界与降级**：craft-anything 默认净室（只做外部观察），读内部源码/二进制须显式 `--deep` 并遵守 clean-room/许可证约束；`mcp_rea_*` 缺失 → craft-anything 顶上，craft-anything 缺失 → REA + browser + 原生工具；降级项在验收报告标注。
- **与开发阶段隔离**：阶段 2 结论只作为工程输入；craft-anything 的 `rebuild` 重建流水线不替代本技能阶段 3 的多 agent 开发与评审流程，只可取其 `check/compare` 结论作参考，不得整包覆盖项目代码。

## 阶段 3 — 开发实施

按阶段 0 解析出的 superpowers `subagent-driven-development/SKILL.md` 的模式执行（这正是 orca 的协调者/worker 模型在本环境的落地）：

0. **开工预检**（照 `references/preflight.md`）：开工前确认 git 工作区干净、测试基线通过。**门禁按项目类型自适应**（先探测项目类型再取门禁清单，不硬编码 PHP）：
   - PHP/Web：`php -l` 语法 + phpunit 最小配置 + 迁移 SQL 测试库演练；
   - **Python 桌面（pywebview）**：`py_compile` 全部变更文件 + 单测套件全量通过（如 `python -m unittest tests.xxx`）+ 无数据库变更时明确「零迁移」结论；有迁移时按项目规则落 `tests/migrations/YYYYMMDD_*.sql`；
   - 前端 Vue：build 成功 + lint 无新增错误。
   项目没有测试基建时，以手工冒烟主流程通过作为基线记录，并为本次变更范围建立最小可执行测试，测试先行原则不因基建缺失而放弃。对任务清单做冲突扫描——共享文件/接口的任务两两列表（谁生产什么、谁消费什么、发现的问题），逐条裁决并记入规划文档"任务清单"节的预检记录；扫描不干净不得派发 Task 1。
0b. **分支隔离与提交节奏**：创建开发分支（复杂并行任务参照 `using-git-worktrees/SKILL.md` 用 worktree 隔离；worktree 创建失败或环境不支持时回退单分支串行，冲突由预检对照表+主控裁决兜底）；提交权限在需求基线确认时向用户申请——已授权则每任务通过两阶段评审后 git commit 一次（保持 BASE_SHA/HEAD_SHA 可追溯）；未授权则不提交，主控逐任务记录变更文件清单。
1. 用 Agent 工具派发工程师 agent（`general-purpose`），每个任务一个 fresh agent。prompt 直接采用 `implementer-prompt.md` 的结构补全：完整上下文、精确文件路径、设计要点、验收标准、自验命令；涉及二进制/Web 解析的任务必须附阶段 2 的解析结论。独立任务并行（参考 `references/batching.md`），有依赖串行。
2. **缺什么拉什么，融合开发**：设计中缺的 SDK/配置/表结构/算法/协议细节，回"方案调研"小节记录的参考地址直接拉取——SDK 走 composer/npm/pip，代码从参考仓库抓取后按本项目规范改造；外部代码必须适配本项目目录结构与命名，依赖记录进验收报告；拉不到或与现状冲突时回阶段 1 补调研或问用户。
3. **贴合实际，禁止揣测**：写码前必须 Read 真实代码、用 DESCRIBE/information_schema 核实真实表结构、看真实接口文档或抓真实响应；agent 交付需引用实际读过的文件与表结构作为依据，无依据部分标记"待核实"。
4. **每任务两阶段评审**（照 `task-reviewer-prompt.md`）：先规格符合性、再代码质量；不通过走 `references\fix-loop.md` 打回实现者修复。主控亲自读 diff 核对，不轻信摘要。
5. 实现遵循 `test-driven-development/SKILL.md`：先写失败测试，再最小实现至通过；调试遵循 `systematic-debugging/SKILL.md` 四阶段根因法。项目无测试基建时按步骤 0 的方式建立最小可执行测试后再走 RED-GREEN。
6. 主控负责集成点：路由注册、公共配置、迁移 SQL 合并顺序（产出 `file_mode/YYYYMMDD_描述.sql`，幂等）。
7. **整体分支终审**（漏洞检测前必做）：全部任务完成后，照 `requesting-code-review/SKILL.md` 派发 code-reviewer 子代理（用其 `code-reviewer.md` 模板，只给精确上下文与变更范围，不给会话历史）——已授权提交时用 `BASE_SHA`/`HEAD_SHA`；未授权提交时用全量 `git diff`（含未暂存）+ 逐任务变更清单替代 SHA 范围。Critical 立即修复、Important 修复完才继续、Minor 记入验收报告；认为评审有误用技术依据反驳。

## 阶段 4 — 漏洞检测（bughunter）

1. 全部开发完成、验收前执行。**框架必须是对自有项目的防御性安全审查**（明确声明"reviewing my own repo"，与 bughunter README 的模型切换指引一致）。
2. 按本次变更涉及的攻击面 Read 对应 hunt-* 技能文件执行检测，本项目高频相关：`hunt-sqli`、`hunt-xss`、`hunt-dom`、`hunt-idor`、`hunt-ssrf`、`hunt-file-upload`、`hunt-csrf`、`hunt-cors`、`hunt-race-condition`、`hunt-business-logic`、`hunt-auth-bypass`、`hunt-spa-api`、`hunt-llm-ai`、`hunt-source-leak`；**桌面端 Python 项目必须另过 [references/desktop-python-attack-surface.md](references/desktop-python-attack-surface.md)**（subprocess 执行、路径遍历写入、目录约束、线程并发、密钥环境变量——Web hunt 清单照不到的类别）。方法论 `bb-methodology`，验证门槛 `triage-validation`（7-Question Gate 中 Q3 资产范围=自有项目，恒为授权），证据规范 `evidence-hygiene`。
3. 检出问题按严重度处理：高危/可利用必须打回对应工程师 agent 修复并复检，直至高危清零；低风险记录进验收报告。

## 阶段 5 — 真实验收

遵循 `verification-before-completion/SKILL.md`（证据优先于声称），按 [references/acceptance-checklist.md](references/acceptance-checklist.md) 逐项执行：

0. **构建与静态门禁**（不通过不得进入验收）：PHP 变更文件 `php -l` 语法通过；前端项目 build 成功；lint 无新增错误；迁移 SQL 先在测试库演练执行并回滚验证。
1. **必须跑真实流程（按项目类型取手段）**：Web 界面 → Agent `browser_use` 实际操作并截图；后端接口 → 真实 HTTP 请求按用户真实调用路径打并核对落库；外部软件 → CLI-Anything harness 实际驱动；**桌面 Python → 测试套件全量重跑 + 真实 CLI/子进程直调 demo（真实命令执行与产物核对）+ 探测/降级路径实测**；二进制/客户端 → `mcp_rea_trace_feature` 验证行为。
2. 每项记录 PASS/FAIL 与证据（截图、响应体、SQL 结果），填入 plan-template 的"验收记录"slot。
3. FAIL 项带证据打回负责的工程师 agent，修复后重走阶段 4 → 5。
4. 循环上限 3 轮，仍不通过则停下向用户报告卡点与已试方案。
5. 全部 PASS 后按 `finishing-a-development-branch/SKILL.md` 收尾分支（合并/PR/保留由用户选择），输出验收报告（路径按阶段 1 步骤 8 的项目惯例探测，本项目为 `tests/YYYYMMDD_功能名_验收报告.md`）：变更清单、测试证据、引入依赖、遗留风险、降级项。

## 回溯审查模式 — 对已完成任务的全流程审计

适用于任务已完成、需要按本技能闭环验收合规性与风险点的场景（不允许跳过检测直接判定合格）。允许只跑部分阶段，入口与规则见 [references/retrospective-audit.md](references/retrospective-audit.md)：

1. **阶段 0 补做依赖解析登记**（来源/版本/路径三列）→ 2. **阶段 1 出审查基线**（三段式：审查目标/风险点/收益，AskUserQuestion 锁定）→ 3. **阶段 3 对照矩阵**（已完成任务逐环节对照本技能要求，裁定 ✅/⚠/✖，⚠/✖ 项说明补做或遗留）→ 4. **阶段 4 漏洞检测**（必做，按 §4 全口径，检出项先红灯回归后修复复跑）→ 5. **阶段 5 验收重跑**（全部测试套件 + 真实流程 demo）→ 6. 验收报告 + 技能包自身缺口评估（回溯审查的固定产物之一：审计中发现的流程摩擦回写本技能的改进建议）。
7. 中断恢复同主线：从对照矩阵与验收记录恢复，已 PASS 的检测/重跑不重做。

## 进度简报与中断恢复

- **进度简报**：每完成一个阶段，向用户一行简报（阶段号、结论、下一阶段动作）；用户可随时打断纠偏。
- **中断恢复**：会话中断或上下文压缩后重新进入时，先读规划文档 + 需求确认单 + git log（或未授权提交时的变更清单）恢复状态，从最后完成的阶段继续，禁止重做已 PASS 的阶段。

## 禁止事项

- 不允许未跑真实流程就宣布完成；不允许凭技能名字面意思臆测其用法（固有形态见上表，环境状态一律以阶段 0 探测为准）。
- 不允许需求基线未获用户三块确认（目标/风险/收益）就进入开发；用户微调后必须更新确认单再确认。
- 不允许揣测式开发：未读真实代码/表结构/接口文档就写实现，或编造不存在的字段、接口、依赖、命令。
- 不允许工程师 agent 各自为战改同一文件不沟通——冲突由主控裁决。
- 不允许跳过 bughunter 检测直接验收。
