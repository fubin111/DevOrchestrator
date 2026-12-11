# 依赖技能清单与安装手册

本清单是可选能力池，不是开工前置条件。阶段 0 只按本次任务实际会调用的能力按需解析与安装（见 SKILL.md"资源纪律"）；未使用的依赖不探测、不安装、不阻断。所有 GitHub 来源均为主仓库官方地址，安装前核对许可证。

## 1. 依赖总表

| 依赖名 | GitHub 来源 | 用途 | 安装方式 |
|--------|-------------|------|----------|
| superpowers-main | https://github.com/obra/superpowers | 规划方法论（brainstorming、writing-plans、subagent-driven-development、TDD 等子技能） | 按第 3 节安装流程（下载仓库 → 定位技能目录） |
| orca-main | https://github.com/stablyai/orca | 编排模型参考（协调者/worker/评审） | 同上（仅作模式参考，其 CLI 不要求安装）。**内核已移植定型**：`pipeline/agent_runtime/orca_orchestrator/`（DAG/claim/幂等结算/熔断/依赖注入），编排内核不再引入替代方案 |
| claude-bughunter-main | https://github.com/elementalsouls/Claude-BugHunter | 漏洞检测 hunt-* 技能包（85 个） | 按第 3 节安装流程；Claude Code 环境可用其自带命令 `/plugin marketplace add elementalsouls/Claude-BugHunter` |
| CLI-Anything-main | https://github.com/HKUDS/CLI-Anything | 控制外部软件的 per-app CLI harness 与生成器 | 按第 3 节安装流程；补充安装 `pip install cli-anything-hub`（运行时按需） |
| aihero-skills-main | https://github.com/mattpocock/skills | 需求盘问（grilling/grill-with-docs）+ 共享语言 GLOSSARY.md 与 ADR 沉淀；另有 to-spec/to-tickets/implement-spec 可选复用 | 按第 3 节安装流程或 `npx skills@latest add mattpocock/skills`；**常见只有 README 版**，子技能用 Glob `**/skills/productivity/grilling/SKILL.md` 定位，缺文件时取全仓库 |
| rea-main（REA v7.0.0） | https://github.com/morluto/rea （MIT，https://rea.tools/） | REA 方法论技能：`reverse-engineer-anything`（native/Electron/安卓/固件逆向的操作手册：何时用、连接恢复阶梯、证据纪律、AgentEnv 构建）+ rea-bug-fix、rea-analysis-optimization 等辅助技能。**安装技能不注册 MCP server**——工具执行层由宿主 `mcp_rea_*` 提供，本技能是手册层 | 按第 3 节安装流程，或从仓库只取 `.agents/skills/` 子目录（仓库体量大，禁整仓库拷贝）；Claude Code 环境可 `npm i rea-agents` 装插件版（自带 rea server） |
| craft-anything | https://github.com/storytold/craft-anything （MIT OR Apache-2.0） | 纯 Rust 逆向研究引擎 + 桌面应用 + CLI + MCP server：311 个工具（17 toolsets）覆盖 native/.NET/Java/Android/Apple/Electron-JS/网站/固件/抓包/数据库/游戏文件；每个工具既是 `craft-anything-cli <id 连字符>` 子命令又是 MCP 工具，结论带置信度/覆盖范围/局限，可证据分页（`core_evidence_browse`） | **不是 SKILL.md 技能包**（无 SKILL.md，不能放入技能根加载）：装发布页预编译 CLI，或 `cargo install --path apps/craft-anything-cli`（需 Rust 1.97+）；`craft-anything-cli doctor` 自检；运行时 `craft-anything-cli commands` 查工具、`craft-anything-cli mcp` 接入 MCP |
| OpenBot | https://github.com/CopilotKit/OpenBot | （候选替代，已评估） | **不采用**（2026-12-02）：Tauri 桌面端 + Docker/K8s 后端的企业级「AI coworkers」独立产品，是完整平台而非可嵌入编排库；无 DAG 编排内核；引入 Docker 栈全新攻击面且与 pywebview 零 Docker 形态冲突。其任务级审批/审计思想已被 orca confirm 门禁 + store 落盘覆盖 |
| skill-creator | https://github.com/anthropics/skills （官方仓库，技能位于 `skills/skill-creator/`） | 执行依赖安装流程（下载归档 → 定位技能目录 → 校验 → 放入技能根） | 按第 3 节安装流程（只取 `skills/skill-creator/` 子目录）；无该技能时直接按第 3 节人工执行（等效） |
| deep-research（开源深度调研） | https://github.com/dzhng/deep-research | 深度调研 agent：多轮检索、交叉验证、产出带引用的研究报告——作为宿主 deep-research-assistant 插件的开源替代 | clone 后按其 README 运行（npm），或按第 5 节准入标准从聚合仓库检索 SKILL.md 格式的深度调研技能安装 |
| anthropics/skills 文档技能 | https://github.com/anthropics/skills （官方仓库，docx/pdf/pptx/xlsx 等位于 `skills/` 子目录） | 交付文档处理：验收报告/需求确认单导出为正式 docx/xlsx/pdf 交付物 | 可选按需：需要正式文档交付时按第 3 节安装对应技能子目录；不需要时 Markdown 工件已满足流程 |

**orca 引擎现状（2026-12-02 联调定型）**：
- VIP 门禁已解耦（产品决策）：`local_llm.list_usable_models(for_orchestration=True)` / `complete_json(orchestration=True)`——orca 编排引擎使用用户自配直连模型不受 VIP 限制，普通聊天/任务入口门禁不变
- 引擎依赖注入已修复：下游任务派发时自动附带上游产出摘要（deps_context），汇聚/汇总类任务真实可用（LLM 真实联调通过：并行生成→依赖注入→汇总）

MCP 工具族 `mcp_rea_*` 为 Trae 产品内置能力，用 ToolSearch 检索加载；若当前产品未提供，按"降级策略"处理，不阻塞流程。JSHOOK 已移除（2026-12-02）：Web/JS 分析由 mcp_rea 的 Web 工具族 + browser 实操覆盖。

## 完备性保证（自举必达）

**本次任务正文实际引用**的每一个外部技能都必须登记来源且来源可达；未使用的依赖不参与核对。阶段 0 收尾按 SKILL.md 步骤 4 核对，任何本次引用项三项皆无（未解析/装不上/无降级）不得进入阶段 1：

| 依赖 | 来源类别 | 保证方式 |
|------|----------|----------|
| superpowers-main | GitHub | obra/superpowers 安装流程；装不上走内置规划流程降级 |
| orca-main | GitHub | stablyai/orca（仅模式参考，无功能依赖） |
| claude-bughunter-main | GitHub | elementalsouls/Claude-BugHunter；装不上走 OWASP 通用审查降级 |
| CLI-Anything-main | GitHub | HKUDS/CLI-Anything；装不上走软件原生 CLI 降级 |
| aihero-skills-main | GitHub | mattpocock/skills；README 版可盘问，子技能缺时走内置盘问纪律 |
| rea-main | GitHub | morluto/rea（MIT，安装方式见第 1 节）；无宿主 MCP 时走手册静态方法降级 |
| craft-anything | GitHub | storytold/craft-anything（MIT/Apache-2.0）；装不上时按第 4 节降级为 REA + browser + 原生 CLI |
| skill-creator | GitHub | anthropics/skills（`skills/skill-creator/`）；装不上时按第 3 节人工手册等效执行 |
| deep-research | GitHub | dzhng/deep-research；装不上时降级为 WebSearch 多轮检索 + WebFetch（恒可用）；宿主 deep-research-assistant 插件存在时优先用插件 |

新技能按第 5 节动态引入后必须回写第 1 节总表与本表，保持"每个引用技能必有来源"不变量。

## 2. 技能根目录解析（按顺序探测）

1. `<userHome>/.trae-cn/skills/`（Trae CN 用户级）
2. `<userHome>/.claude/skills/`（Claude Code 用户级）
3. `<userHome>/.agents/skills/`（Codex/OpenCode 用户级）
4. `<workspace>/.trae/skills/`（项目级）

用 Glob 逐一探测每个依赖的技能目录（目录名含 SKILL.md 即命中）。已知的下载后嵌套布局（源自 GitHub 归档包，解压后多一层仓库目录）：

- superpowers-main：`<root>/superpowers-main/`，子技能在 `superpowers-main/skills/<name>/SKILL.md`；若只有顶层 `SKILL.md` 说明只装了 README 版，子技能路径用 Glob 搜 `**/skills/writing-plans/SKILL.md` 定位
- claude-bughunter-main：hunt-* 技能通常在 `<root>/claude-bughunter-main/**/skills/hunt-*/SKILL.md`，用 Glob `**/skills/hunt-sqli/SKILL.md` 定位
- CLI-Anything-main：per-app 技能在 `<root>/cli-anything-main/**/skills/cli-anything-*/SKILL.md`，生成器 Glob `**/cli-anything-generator/SKILL.md`
- aihero-skills-main：子技能在 `<root>/skills-main/skills/<productivity|engineering>/<name>/SKILL.md`，盘问原语 Glob `**/skills/productivity/grilling/SKILL.md`；只有顶层 SKILL.md 即 README 版，需从 GitHub 取全仓库
- rea-main：子技能在仓库 `.agents/skills/<name>/SKILL.md`，核心技能 Glob `**/.agents/skills/reverse-engineer-anything/SKILL.md`；只取该子目录安装
- craft-anything：**不是 SKILL.md 技能目录**，用 `Get-Command craft-anything-cli`（或 `craft-anything-cli --version`）探测可执行文件位置与版本；未安装时从 releases 取预编译 CLI 包或 `cargo install --path apps/craft-anything-cli`（需 Rust 1.97+）

解析结果记录到规划文档，本任务内复用，不重复探测。

**登记表三列（硬要求）**：每个依赖登记 **来源**（GitHub 仓库 URL；分发时随包附带的归档也可作为来源，登记其相对路径）、**版本/校验时间**（版本号或下载日期）、**实际路径**（阶段 0 探测到的 SKILL.md 所在目录）。归档与已装技能目录版本漂移时，以已装目录为准并在登记表注明差异（例：归档 zip 为旧版本快照、已装目录含更新）。

**技能加载预算**：README/SKILL.md 大文件只读 frontmatter + 头部决策段（≤100 行），references 按需 Grep 定位后小节读取，禁整包加载；超大依赖的深读一律走 Explore 子代理，只回收结论。

## 3. 安装流程（缺哪个装哪个）

0. 已存在同名技能目录且可加载时直接复用，不重复下载；单任务新增依赖 ≤2 个，装不上按第 4 节降级继续。
1. 确定目标技能根：Trae CN 用 `<userHome>/.trae-cn/skills/`，Claude Code 用 `~/.claude/skills/`（与当前会话产品一致，不混装）。
2. 下载来源仓库的归档（zip）或 sparse-checkout，**只取技能目录，不整仓库拷贝**。
3. 在临时目录解压，定位含 `SKILL.md` 的技能目录（注意上表的嵌套布局），校验 frontmatter 的 `name` 与目录名一致。
4. 移动到目标技能根下；已存在同名目录时先报告用户，未经确认不覆盖。
5. 安装后 Read 其 SKILL.md 验证可加载，并把实际路径写回规划文档。
6. 补充运行时依赖按需安装：CLI-Anything 用 `pip install cli-anything-hub`；bughunter 无需额外安装即可 Read 使用其技能文件。

## 4. 降级策略（依赖确实装不上时）

| 缺失项 | 降级方案 |
|--------|----------|
| superpowers 子技能 | 用内置规划流程替代：意图澄清 → 设计文档 → 小任务拆分（带文件路径与验证步骤）→ 实现+评审循环 |
| claude-bughunter | 改用通用防御性安全审查：按 OWASP 类别（SQLi/XSS/IDOR/SSRF/文件上传/越权/并发/业务逻辑/LLM 注入）逐项人工检查变更代码 |
| CLI-Anything | 外部软件改用其原生 CLI/脚本直接控制，或安装该软件官方 CLI |
| REA MCP | 先 Read REA 技能手册（`reverse-engineer-anything/SKILL.md` + 其 `references/connection-and-recovery.md` 恢复阶梯，来源见第 1 节）诊断连接问题；宿主确无 mcp_rea_* 引擎时，按手册的静态方法退化为字符串/导出表静态分析（二进制）+ browser 实操 + DevTools 协议（Web） |
| craft-anything CLI | 改用 REA MCP + browser 实操覆盖同等目标（程序/网站/移动端/游戏/文件）；REA 也缺失时按 REA 手册静态方法 + 原生工具（objdump/strings/DevTools 协议）降级 |
| 深度调研能力 | WebSearch 多轮检索 + WebFetch 逐篇阅读替代（deep-research 开源包/宿主插件均缺失时） |

REA 与 craft-anything 互为降级备份；二者的主源路由、交叉验证与证据台账规则见 SKILL.md 阶段 2 的"REA 与 craft-anything 混合使用定义"小节。

## 5. 能力缺口动态获取（从 GitHub 检索安装新技能）

仅 T2/T3 且在本地已注册技能与第 1 节已装依赖都覆盖不了时启用；与本地技能重复的候选直接跳过。按此标准组合优化本技能包：

**触发示例**：特定框架测试技能、文档/表格处理、消息渠道集成、图像处理、部署发布等，本包现有依赖覆盖不了。

**检索方法**：
1. `WebSearch` 按能力关键词 + "agent skill" / "SKILL.md" / "claude skills" 检索
2. 优先翻聚合仓库与官方仓库：
   - **VoltAgent/awesome-agent-skills**（https://github.com/VoltAgent/awesome-agent-skills ，1100+ 技能聚合）
   - **travisvn/awesome-claude-skills**（https://github.com/travisvn/awesome-claude-skills ，社区精选清单）
   - **anthropics/skills**（https://github.com/anthropics/skills ，官方技能仓库）
3. 锁定候选后 `WebFetch` 核对其 SKILL.md 真实内容，再决定安装；命中第 6 节已评估不引入清单的候选直接跳过

**准入标准（全部满足才装）**：
- 格式兼容：带合法 frontmatter（`name` + `description`）的 SKILL.md，即插即用
- 来源可信：主仓库官方/社区认可（聚合清单收录、star 数量与近 6 个月提交活跃度可查）
- 许可证允许：MIT / Apache / CC 等允许复制分发
- 无危险模式：不要求预先执行远端脚本、不索取凭据、不引导外传数据；内容与描述相符

**拒绝标准（任一命中就不装）**：
- 纯提示词堆砌、无实质流程或工具的"伪技能"
- 依赖闭源付费服务且不可降级
- 与现有依赖能力重复（优先组合现有技能解决，不重复引入）

**安装与登记**：
1. 按第 3 节流程安装到技能根，Read 验证可加载
2. 回写第 1 节总表（名称、GitHub 来源、用途、安装方式），并标注"动态新增 + 日期 + 因何任务引入"——本手册随使用持续组合优化
3. 首次实战使用后记录效果；连续两次无效或引入问题的，从总表移除并注明原因

## 6. 已评估不引入（防止重复调研，评估记录）

| 候选 | GitHub 来源 | 评估结论 |
|------|-------------|----------|
| OpenBot | https://github.com/CopilotKit/OpenBot | 不采用（见总表：完整平台非编排库，2026-12-02） |
| spec-kit | https://github.com/github/spec-kit | 不采用（2026-12-02）：规格驱动开发流程与 superpowers brainstorming/writing-plans 能力重叠，且其流程接管风格与本技能"主控编排"角色冲突 |
| BMAD-method | https://github.com/bmadcode/BMAD-method | 不采用（2026-12-02）：多 agent 全流程接管框架，与本技能自身编排定位重复，引入会造成双编排层 |
| Code-Reviewer（sanyuan0704） | https://github.com/sanyuan0704 | 不采用（2026-12-02）：P0-P3 分级评审与 superpowers requesting-code-review（code-reviewer.md 模板 + Critical/Important/Minor）重叠 |
| planning-with-files（OthmanAdi） | https://github.com/OthmanAdi/planning-with-files | 不采用（2026-12-02）：跨上下文持久任务规划已由 plan-template（规划文档+确认单+验收记录工件链）覆盖 |
| aihero 盘问技能 | 按内置盘问纪律替代：设计树逐分支提问（目标/场景/数据流/计费权限/兼容/验收期望），每轮 ≤4 问直到无未决分支；共享语言用项目内既有文档代替 GLOSSARY.md |
