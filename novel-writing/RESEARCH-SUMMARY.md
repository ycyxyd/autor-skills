# 长小说 Skills 研究总结（2026-12-29）

只读克隆于本目录（`--depth 1`），未运行任何仓库脚本，未复制代码/原文；产出为 Yang 自有 `~/workspace/custom-skills/novel-writing/SKILL.md`。

## 逐仓要点
- **ani-book-skill**（Apache-2.0）：最完整的长篇生产系统——一句话到成书、卷/章计划、连续性账本（continuity-ledgers）、审计修复、导出就绪章、中文 humanization 与英文小说分册。借鉴：生产回路+账本思想。注意 Apache 需保留 NOTICE（我们未复制代码，仅思想借鉴）。
- **oh-story**（MIT）：14 skill 网文包，扫榜/拆文/长篇写作/去AI味（story-deslop 三层扫描）/封面/发行。Yang 的 story-writing 已以此为骨架；长篇版复用细纲守卫与 deslop 流程。
- **chinese-novelist-skill**（MIT）：三层递进问答锁定偏好→规划二次确认→创作→自动校验修复；适合开书访谈环节。
- **story-skills**（MIT）：manuscript bible + reader panel（多视角冷读）+ evals；借鉴冷读/读者面板。
- **book-writer-skill**（MIT）：Book Memory Bank、每章记忆更新协议（CRITICAL）、并行起草与审校、humanizing & voice；借鉴入账纪律。
- **Claude-Book**（MIT）：bible/{characters,universe,structure,style} + timeline/ + state/ + agents 分工；借鉴 bible 分册布局。
- **novelops-skill**（MIT）：工程化最强——写章前准备、信息边界（knowledge-boundary）检查、审计维度、状态提取、钩子压力复核、文件纪律与 schema。借鉴审计与信息边界。
- **humanizer-de（marmbiz / F-DK fork）**（MIT，源自 blader/humanizer）：德语五遍流程、决策表、语域档案、false-positive 豁免。两仓近同，取其流程思想。
- **claude-menschlich**（MIT）：德语 AI 标记优先序+禁用表+Deutsch-Spezifika，轻量实用。
- **英文去AI**：blader/humanizer（MIT，基于 Wikipedia "Signs of AI writing"）：意义膨胀、AI 高频词（delve/tapestry/pivotal…）、-ing 浅层分析、否定排比、三段式、破折号滥用；要点是「删模式+加声音」，强模式单次出现即改、弱模式看聚集。

## 设计决策（Yang 版差异点）
1. 三语成书是核心增量：bible/glossary 三列 + manuscript/zh|en|de + 中文定稿后文学化改写（非直译），现有公开 skill 均无此完整链路。
2. 章成对验收（时间/数字/站位/伏笔/信息边界）防三语错位，为自创节点。
3. 去AI味做成独立节点且中英德各有具体清单（含翻译腔、德语模板连接词）。
4. 出版规格直接接 Yang 已验证的 Albato/三语路由/KDP 人工点击/分阶段放权；预留视频剧本改编接口。
5. 与 story-writing 分工：网文连载 vs 长篇成书，避免重复维护。
