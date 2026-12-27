---
name: story-writing
description: 小说/网文写作全流程：扫榜选材、拆文、大纲细纲、正文、追踪状态、去AI味、封面、发行。Use for novels and serialized fiction. 以 zenstory-ai/oh-story 方法为骨架整合改写。
---

# 小说写作 Skill（小飞版）

出处与协议：骨架整合改写自 zenstory-ai/oh-story（MIT，14 skill 网文包）；辅以 kshanxs/book-writer-skill（MIT，Book Memory Bank/冷读）、danjdewhurst/story-skills（MIT，manuscript-bible/reader-panel）、unkarelian/fiction-prose-style（MIT，文风偏好）、jurigis/avoid-ai-writing-multilingual（MIT，德语去AI味）。不整段复制原文；原仓库在 ~/workspace/research/writing-skills/ 备查（只读，不运行其脚本，运行前先审查）。

## 核心理念
- 套路 = 确定性的情绪满足：先摸清题材风口与读者期待，再用钩子、爽点、期待感搭自己的书；剧情走向 Yang 拍板，小飞按敲定方案推进。
- 文件系统当记忆：设定/大纲/正文/追踪分目录落盘，跨会话从文件续写，不靠上下文记忆。
- 写作与排版/发行分离：先定稿，再进 EPUB/印刷/KDP 流水线（见 picture-book skill 与出书工作流）。

## 流程（节点式）
1. 扫榜选材（story-long-scan/short-scan 思想）：目标平台（KDP/番茄/起点等按 Yang 定）题材热度、人设、开篇切入点；输出选题卡：题材、卖点一句话、目标读者、竞品 3 本。Gate: Yang 选。
2. 拆文（analyze）：拆 1-2 本爆款的黄金三章、爽点节奏、章尾钩子、伏笔回收；只学结构不抄文字。
3. 设定集：世界观规则、人物卡（欲望/缺陷/口头禅/关系）、势力、时间线；分「作者真相 / 读者已知」双线，揭示前不混用。
4. 大纲：卷纲→章纲→细纲（单章或区间）；每章标：目标、冲突、爽点、钩子、伏笔埋/收。缺细纲不写正文（守卫）。
5. 正文：按细纲写，一章一文件；写前只调本章相关状态（状态卡节选+出场人物卡+细纲），不塞整本设定。章尾留钩子；半截断章、大纲词漏入正文自动扫。
6. 追踪入账（每章写完必做）：更新 追踪/ 状态卡、伏笔清单、角色状态、双时间线；上一章未入账不写下一章。
7. 一致性检查：人设/设定/时间线/伏笔四查；冷读（cold read）：以陌生读者视角读关键章，标无聊/看不懂/出戏处。
8. 去AI味（deslop）：中文查套话连接词、排比堆砌、解释腔；英文用 prose 偏好（真诚叙述、具体生活细节、情感直说、不解释场景意义）；德语用 avoid-ai-writing-de 模式表（见 picture-book 写作层）。改完第二遍复查防套话复活。
9. 封面：生图优先级 ComfyUI>FreeLLMAPI>FCC>Codex>Claude；无字图+后期排版书名作者；QA 水印/分辨率（同绘本铁律）。
10. 发行：EPUB/元数据包走 Windmill f/book/*；分阶段放权（新类型人工把关，连续3版无问题 Yang 确认后自动）；AI 申报；一次一本。

## 文风要点（整合）
- 叙述者与人物同世界，不站高处眨眼；近距离第三人称要像 POV 人物说话。
- 具体可感的日常物，每物至多一个小人情细节；情感用身体和行为显，不用旁白解释意义。
- 熟词可用，熟套路句式禁用；一句话点到即止。
- 儿童/青少年向：短句、朗读节奏、重复 refrain 是功能不是毛病。

## 目录约定
novel/<slug>/{设定/,大纲/,正文/,追踪/{状态卡.md,伏笔清单.md,角色状态.md,双时间线.md},封面/,发行/}
追踪状态以文件为准；换会话先读追踪再动笔。

## 与 Yang 工作流衔接
小飞大脑写作，Paperclip 项目/审批跟踪，Windmill 打包发行；经验按类更新 Notion 出书文档；连续成功版数记账，成熟才放权自动发布。
