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

## 交付前自校验（2026-12-27 EPUB 乱码教训推广，强制门）
任何成品交付/上传前自己先校验，不把未校验文件给 Yang：
- EPUB：nav 目录项存在且 properties="nav"、cover-image 标记、外部 CSS 文件链接且禁止内联 <style>（防样式代码外泄成正文乱码，逐页抽查）、zip 完整性（mimetype 首项不压缩）、图片数与章节一致、元数据齐全。缺 nav 会被 Google Play 拒绝处理。
- PDF：页数、出血、字体嵌入、文字不溢出。
- 正文稿：大纲词/提示词不漏入正文、章节号连续、无半截断章。
- 交付前打开预览逐页/逐章抽查，校验结果写进交付说明；修后重新全量校验。

## 版式与封面设计（2026-12-27 整合 huashu-design，MIT；2026-12-28 经《小狐狸的柏林之旅》实验版验证、Yang 满意，作儿童读物 v1 先行（Yang 定调并不太理想、将来肯定更新，已知不足与迭代方向见 picture-book skill v1 节）；Yang 规矩：写书与做版的所有工作流都用）
详版见 picture-book skill「版式设计」节，要点：
- 你是设计师：产出认不出是 AI 做的；窄桥=事实对/资产真/方向 Yang 选/字读得见/交前亲眼看渲染图。
- 画面先行、一页一主角、留白是构图；图片保原始宽高比绝不拉伸。
- 字体推理：内容→语言→温度→字体名；字号音阶推导（小说正文 1.25、封面 display 脱离音阶）；中文行长 28-32 字最佳、行高 1.8-2.0；正文宋/黑/楷，标题可用老宋/明朝体 display；中文无斜体，强调换字重；fallback 西文在前。
- 色彩从题材长，2-3 有彩色收敛，强调色只用一处；删 AI 模板装饰（紫渐变/胶囊/编号/全大写标签）。
- 封面层级：标题最大、副标题在其下、**封面不放作者名**（Yang 2026-12-29 新规）；作者名只在版权声明页与元数据。
- 文字不裁切：布局预算断言；EPUB 外部 CSS 文件、禁内联 style 防乱码外泄。

- 插图一致性（小说封面/插图同规，详版见 picture-book skill v1 节）：角色锚点 YAML 原样拼接只换动作表情景别；纯色底母图+IPAdapter 权重 0.42 锚定身份；人物与背景两段式合成+接触阴影落地；故事构图禁止看镜头自拍；地标/场景可辨认；每图候选≥4、清单验收、漂移只重出单张。
- 自校验门：交付前跑 validate 脚本全量检查（EPUB nav/cover-image/外部 CSS 无外泄/图片数、PDF 页数出血字体嵌入无乱码、封面尺寸），全 PASS 才交付，校验结果写进交付说明。

## 长小说线 Windmill 固化（2026-12-29）
- 纯节点（Windmill default）：`f/novel/bible_init`（bible/characters/timeline/glossary 骨架）→`f/novel/chapter_state`（章数/字数/缺章/进度）→`f/novel/deai_check`（中英德套话/重复4gram/句长方差机械信号）→`f/novel/package_check`（三语章数一致/字数比例/英德纯语言/EPUB齐全）；flow `f/novel/novel_line` 测试 job 01a2bf7a-cd06-d0dc-2059-f8e1c150adab success PASS。运行：`POST /api/w/default/jobs/run/f/f/novel/novel_line`（路径双 f）。
- 判断节点留小飞：选题/人物弧光/母题/正文写作/去AI改写/译文质量/发行放权；Paperclip 项目「AI 长小说线」DOY-37 in_review，成熟度0待Yang验收，不自动发布。
- 残余：章节生成与三语翻译仍实验期手搓；EPUB 构建沿用 f/book 管线未接小说线；novel-writing 空目录待与本 skill 合并口径。
