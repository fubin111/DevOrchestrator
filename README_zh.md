# dev-orchestrator — 自举式整合开发技能包

一套开箱即用的开发任务编排技能包：拿到任何机器上，先按任务规模分级（T0-T3），再按需解析依赖（只装本次用到的，装不上就降级），然后按"需求确认 → 调研规划（按级别）→ 开发 → 漏洞检测 → 真实流程验收"的闭环交付。不用于纯问答、查询或无代码改动的任务。

## 快速开始

1. 把整个 `dev-orchestrator/` 目录复制到你的技能根目录（任选其一，与会话产品一致）：
   - Trae CN：`<用户目录>/.trae-cn/skills/`
   - Claude Code：`~/.claude/skills/`
   - 项目级：`<workspace>/.trae/skills/`
2. 对 agent 说"开发 XX 功能"（或直接输入 `/dev-orchestrator`）即触发；技能自动进入阶段 0 自举。
3. 按需确认依赖安装与 git 提交授权；T0/T1 任务不会触发 GitHub 依赖安装。

## 执行闭环全景

```
分级           先定 T0-T3（文件数/跨端/计费权限迁移/逆向风险），按级别决定投入
阶段0 依赖      只解析本次用到的依赖（来源/版本/路径登记）→ 缺失才装（≤2）→ 装不上降级
              → 本地等效技能优先；未使用依赖不探测、不安装、不阻断
阶段1 需求      T0 一句话复述；T1 ≤2 问 + 精简确认；T2/T3 grilling 盘问 → 三段式确认单
              → 历史问题分析 → 衍生需求挖掘 → 基线锁定（未锁定不得开发）
阶段2 解析      REA（二进制/协议/Web/JS）· craft-anything（多目标证据化研究）· CLI-Anything（外部软件），按需
阶段3 开发      T0 主控直做；T1 单 agent 一次评审；T2/T3 开工预检 → 分支隔离
              → 逐任务（实现→两阶段评审→fix-loop→提交）→ 整体分支终审
阶段4 漏洞      bughunter 防御性审查，按攻击面选 hunt-*，高危清零
阶段5 验收      构建门禁 → 真实流程验收（browser 实操/真实 HTTP/真实驱动）→ FAIL 打回
              循环（3 轮上限）→ 分支收尾 → 验收报告
全程            每阶段进度简报 + 中断恢复（读工件续跑，不重做已 PASS 阶段）
```

## 文件索引

| 文件 | 用途 |
|------|------|
| `SKILL.md` | 编排主流程（阶段 0-5、回溯审查模式、禁止事项）——执行时以它为准 |
| `references/dependencies.md` | 依赖清单、GitHub 安装手册、降级策略、能力缺口动态获取准入标准、已评估不引入清单 |
| `references/requirement-confirmation.md` | 三段式需求确认单模板（目标/风险/收益 + 历史问题 + 衍生需求 + 融合清单） |
| `references/plan-template.md` | 规划文档强制模板（需求基线/方案调研/解析结论/设计/任务清单/验收记录） |
| `references/acceptance-checklist.md` | 验收清单模板（构建门禁 + 功能/回归/安全验收项） |
| `references/preflight.md` | 开工预检（工作区/基线/任务冲突扫描） |
| `references/implementer-prompt.md` / `task-reviewer-prompt.md` / `code-reviewer.md` | 工程师实现 / 任务评审 / 分支终审的 prompt 模板 |
| `references/fix-loop.md` / `batching.md` | 评审不通过的修复循环 / 任务并行分组 |
| `references/retrospective-audit.md` | 回溯审查模式：对已完成任务按本闭环做全流程审计 |
| `references/desktop-python-attack-surface.md` | pywebview 桌面端专用攻击面清单（subprocess/路径遍历/并发/密钥） |

## 依赖技能（阶段 0 按需解析安装，只用本次任务需要的，详见 dependencies.md）

| 依赖 | 来源 | 用途 |
|------|------|------|
| superpowers-main | obra/superpowers | brainstorming/writing-plans/SDD/TDD 等方法论子技能 |
| orca-main | stablyai/orca | 编排模型参考（编排内核已移植定型） |
| claude-bughunter-main | elementalsouls/Claude-BugHunter | 85 个 hunt-* 漏洞检测技能 |
| CLI-Anything-main | HKUDS/CLI-Anything | 外部软件 per-app CLI harness 与生成器 |
| aihero-skills-main | mattpocock/skills | grilling 需求盘问 + GLOSSARY.md 共享语言 |
| skill-creator | anthropics/skills | 执行依赖安装流程 |
| deep-research | dzhng/deep-research | 开源深度调研（宿主插件缺失时的替代） |
| anthropics/skills 文档技能 | anthropics/skills | docx/pdf/xlsx 交付文档导出（按需） |
| REA（rea-main） | morluto/rea | 逆向方法论手册层，配合宿主 MCP 做二进制/Web 解析；未提供时自动降级 |
| craft-anything | storytold/craft-anything | 纯 Rust 逆向研究引擎（CLI + MCP，311 工具），覆盖程序/移动端/游戏/网站/文件；无 SKILL.md，按 CLI 使用 |

## 维护

- 版本漂移：zip 归档与已装技能目录不一致时，以已装目录为准并在规划文档登记表注明。
- 能力缺口：现有依赖覆盖不了的能力，按 dependencies.md 第 5 节准入标准从 GitHub 动态补装并回写总表——本技能包随使用持续组合优化。
- 流程改进：回溯审查中发现的流程摩擦，回写 SKILL.md。
