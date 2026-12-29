---
name: novel-writing
description: 长小说全流程（Yang 自有版）：单一设定源 bible、三语 manuscript、中文定稿后英德文学化改写、去AI味、成对验收、连贯性审计、正式出版与视频剧本接口。Use for long novels / 长篇小说 / Roman.
---

# 长小说 Skill（小飞版 v1，2026-12-29）

> 来源声明：本文件为 Yang 自有原创整合，只借鉴公开仓库的**结构思想**（见文末出处表），不复制任何仓库的代码或原文。研究仓库只读存放于 `~/workspace/research/novel-skills/`，运行其脚本前须先审查。与 `story-writing`（网文/短中篇连载）分工：本 skill 管**长篇成书**（≥8 万字、成卷、正式出版三语）；网文追更节奏仍走 story-writing。

## 0. 铁律（违反即停）
1. **单一设定源**：一切事实只认 `bible/`，正文与设定冲突时改文或经 Yang 批准改 bible，禁止两处各记一份。
2. **主稿中文先定稿**：`manuscript/zh/` 未经 Yang 验收定稿，不启动英/德改写；英德是**文学化改写非直译**（见 §5）。
3. **缺细纲不写正文；上章未入账不写下章；未成对验收不交付。**
4. **去AI味是独立节点**，不是写时顺手：每章定稿前必过 §6 清单并留痕。
5. 分阶段放权：新书/新类型人工把关，连续 3 版无问题且 Yang 确认后才可自动发布；KDP 由 Yang 本人点击，小飞只备齐文件与清单。AI 内容如实申报。
6. 交付前自校验（EPUB nav/cover/CSS 不外泄、PDF 页数字体、章节连续、无大纲词漏入），修后全量重验，结果写进交付说明。

## 1. 项目目录（每书一仓式布局）
```
novel/<slug>/
  bible/                 # 单一设定源，唯一真相
    glossary.md          # 三列术语表（见 §2）
    characters.md        # 人物卡：欲望/缺陷/口头禅/关系/三语名
    timeline.md          # 双时间线：作者真相 / 读者已知
    foreshadow-ledger.md # 伏笔账：埋设章/回收章/状态
    world.md             # 世界规则、地理、势力、站位图要点
    style.md             # 本书文风锚：句长带、POV、禁用词、样段指针
  outline/               # 卷纲→章纲→细纲（每章：目标/冲突/钩子/伏笔埋收/出场人/站位）
  manuscript/
    zh/  ch001.md ...    # 主稿，定稿后冻结（改动走 errata 记录）
    en/  ch001.md ...    # 文学化改写，与 zh 章号一一对应
    de/  ch001.md ...
  tracking/              # 状态卡、角色状态、审计报告、验收单
  cover/  release/       # 封面源与三语发行包
  adaptation/            # 视频剧本接口（§9）
```
文件系统当记忆：换会话先读 `tracking/` + bible 节选再动笔；写章时只调本章相关状态（细纲+出场人物卡+相关伏笔），不塞整本设定。

## 2. Bible 规格
- **glossary.md 三列**：`中文 | English | Deutsch | 备注（首次出现章/禁用变体）`。人名、地名、专有名词、招式/机构名全入表；英德改写时只用表内译名，新词先入表再入文。德语注意词性/复数/复合词拼写，英语注意大小写与连字符。
- **characters.md**：每人一卡——三语名、年龄/外貌锚点（防漂移）、欲望、缺陷、说话方式、关系网、**信息边界**（他知道什么/不知道什么）、当前状态指针。
- **timeline.md 双线**：事件按故事内时间排序，标注「作者真相」与「读者已知（揭示章）」；揭示前正文不得混用真相视角。
- **foreshadow-ledger.md 伏笔账**：`编号 | 内容 | 埋设章 | 计划回收章 | 实际回收章 | 状态（open/paid/dropped经批准）`。每章入账时更新；卷末审计 open 项必须有去向。
- 设定变更走「变更单」：改 bible 时在 tracking 记录原因与受影响章节，逐章复核。

## 3. 创作流程（节点式，Paperclip 跟踪 / Windmill 打包）
1. **选题卡**：题材、卖点一句话、目标读者、三语市场（Play 简中/英/德、KDP 英/德/繁）、竞品 3 本。Gate：Yang 选。
2. **拆文**：拆 1–2 本同类书的开篇、节奏、章尾钩子、伏笔回收——只学结构不抄文字。
3. **建 bible + 卷纲**：先设定后大纲；人物欲望/缺陷与主线冲突对齐。
4. **细纲**：逐章或按区间；无细纲不开写（守卫）。
5. **正文（zh）**：一章一文件；章尾留钩子但不半截断章；对话推动信息，不用旁白讲设定。
6. **入账**：更新状态卡、伏笔账、角色状态、双时间线；未入账不写下章。
7. **去AI味节点**（§6）→ **成对验收**（§7）→ 冷读（陌生读者视角标无聊/看不懂/出戏）。
8. **卷审计**（§8）后冻结 zh 定稿，启动英德改写（§5），再过 §6/§7 对应语言版。
9. **封面与发行**（§8 出版规格）；经验更新 Notion 出书文档，连续成功版数记账。

## 4. 中文主稿写作要点
- 近距离第三人称为主（除非 style.md 另定）：叙述贴 POV 人物的感知与措辞，不站高处点评。
- 具体可感的日常物承载情感；情感用身体与行为显，不用旁白解释意义。
- 每章一个明确目标与阻力；爽点/情绪落点与钩子在细纲里先定，正文兑现。
- 章长带在 style.md 定（如 3000–5000 字），偏离须有理由（高潮章可长，过渡章宜短）。

## 5. 英德文学化改写（非直译）
原则：**译场景与效果，不译句子**。允许重组句序、拆并句、换意象（等效文化意象）、调整对话口语度；禁止增删情节、改数字/时间/站位、改伏笔指向。
- 输入：zh 定稿章 + glossary + 本章细纲 + style.md 的目标语样段。
- 习语/笑点/称谓：找目标语等效说法，找不到则改写为效果相同的新表达，并在验收单标注。
- 节奏本地化：英语偏短句推进与具体动词；德语允许长句但主句骨架须清晰，复合词克制，情态小品词（doch/ja/eben）只在对话里自然出现。
- 数字、日期、度量衡：事实不变，格式本地化（日期序、千分位、小数点），验收时逐项对回 zh。
- 每章改写后自问：母语读者读起来像原创小说，还是像翻译？后者重写该段。

## 6. 去AI味节点（逐章必过，清单留痕于 tracking/）
通用：句长要有呼吸差（长短交错，忌等长排队）；删「总结腔」段尾（把刚演完的再讲一遍）；删解释场景意义的旁白；具体代替抽象；一处只用一个比喻且须新鲜。
### 中文清单
- 套话连接词：与此同时、值得一提的是、不可否认、总而言之、换句话说（连用即删）。
- 排比堆砌：三段以上同构排比只留最强一处；「不是……而是……」每章 ≤1。
- 总结/升华腔：章尾「这一刻，他终于明白……」式点题，改回动作或对话收尾。
- 解释腔：人物心理被旁白全盘解说——改为行为、停顿、说错话。
- 翻译腔（回译污染）：被动句滥用、「进行/做出+名词」、代词密度过高、长定语前置。
- 高频 AI 词：璀璨、交织、勾勒、仿佛在诉说、眼中闪过一丝、嘴角微微上扬（滥用即换具体动作）。
### English checklist
- AI vocabulary: delve, tapestry, pivotal, crucial, vibrant, landscape (abstract), showcase, testament, underscore, intricate, foster, enhance — replace with plain words.
- Significance inflation ("marks a pivotal moment", "stands as a testament") → state the fact, let reader judge.
- Superficial -ing tails ("..., highlighting/reflecting/showcasing...") → cut or make a real clause.
- Negative parallelism ("not just X, but Y") and rule-of-three everywhere → ration strictly.
- Em-dash overuse; copula avoidance ("serves as" for "is"); synonym cycling for the same character/object.
- Generic closers and one-line "profound" paragraph endings → end on action/image/dialogue.
- Vague attribution ("experts say") in narration → name it or cut it.
### Deutsch-Checkliste
- Template-Konnektoren: „Darüber hinaus / Zudem / Nichtsdestotrotz / In diesem Zusammenhang / Es ist wichtig zu beachten, dass" — streichen oder durch schlichtes „und/aber" ersetzen.
- Floskel-Wörter: „faszinierend, vielschichtig, nahtlos, wegweisend, im Herzen von, eintauchen in, Welt von" (Marketing-Ton) → konkrete Angabe statt Adjektiv.
- Nominalstil & Passiv-Häufung („wird durchgeführt/ermöglicht") → aktive Verben, handelnde Personen.
- „Nicht nur …, sondern auch …" und Dreier-Aufzählungen als Standardrhythmus → rationieren.
- Anglizismen/Übersetzungskalk: „Sinn machen" (statt ergeben), falsche Freunde, englische Satzmelodie mit deutschem Wortschatz.
- Zusammenfassungs-Schluss („Zusammenfassend lässt sich sagen") im Roman → Szene endet mit Handlung/Bild/Dialog.
- Gedankenstrich- und Doppelpunkt-Inflation; jeder Absatz gleich lang → Satzlängen variieren.
- False Positives schonen: Fachbegriffe, Zitate, bewusstes Stilmittel der Figurenrede nicht „glätten".
执行：扫描→标注→改写→**第二遍复查**（套话常在改写中复活）→验收单记录代表性改动。只删模式不加声音不够：保留人物口头禅、不完美的停顿、具体生活细节。

## 7. 章成对验收（防错位，zh↔en、zh↔de 各一份）
逐章对照表，任一不一致即退回：
- **时间**：故事内日期/时辰/时长/先后序；**数字**：年龄、金额、距离、人数、编号。
- **站位**：人物位置、朝向、谁在场/不在场、物品归属与状态（伤势、衣着、持有物）。
- **伏笔**：埋设/回收点与 ledger 编号对应，英德不得提前泄露或弱化指向。
- **信息边界**：人物在该章知道什么，三语一致；POV 不越界。
- **术语**：glossary 三列逐词核对，禁用变体零出现（脚本 grep）。
- 章号/标题/段落功能对应（可拆并句，不可漏段）；对话归属无误。
验收单存 `tracking/acceptance-chNNN-{en,de}.md`，含核对人（小飞/Yang）与结论。

## 8. 连贯性审计与正式出版
**审计**（每卷末 + 全书定稿）：时间线连续性、人物状态漂移、伏笔 open 清单、设定规则自洽、信息边界、重复场景/口头禅滥用、章长与节奏曲线。产出审计报告，问题分级（阻断/应改/可选），阻断项清零才进发行。
**出版规格**（沿用绘本线已验证标准，适配长篇）：
- 封面：标题最大、副标题次之、作者行 `Autor: Dong Yang`（德）/ `by Dong Yang`（英）/「作者：Dong Yang」（中）底部小字弱化；出版社 Albato 纸船 logo；生图优先级 ComfyUI > FreeLLMAPI > FCC > Codex > Claude，无字图+后期排版，查水印/分辨率。
- 前置页：序言（作者的话，三语各写非直译）、版权声明页（书名/副标题、作者 Dong Yang、出版社 Albato、© 年份、禁止复制声明、**AI 辅助创作、人工审校**声明、kontakt@albato.de）。
- 语言路由：Play Books 简中/英/德；KDP 英/德/繁中（繁中由简中脚本转换后人工抽查，KDP 由 Yang 点击）。
- 定价：长篇电子书建议 4.99–7.99 EUR（按字数/卷数 Yang 定），首发可设 0.99 EUR 三个月推广（上架后才能建，德国 Buchpreisbindung 资格届时核）；纸书按页数与印刷成本另算，内页 ≥24 页（KDP 平装下限）长篇天然满足。
- 发行包：EPUB（nav/cover 标记、外部 CSS）、印刷 PDF（出血/字体嵌入）、封面三语版、元数据三语表；Windmill `f/book/*` 打包，Paperclip 跟踪审批。

## 9. 视频剧本改编接口（未来线，预留）
- `adaptation/` 下由定稿章生成：分场表（场号/地点/时间/出场人/站位/核心冲突/钩子）、对白本（只留可演对白+动作提示）、视觉锚（人物外貌锚点引 bible/characters，场景参考图清单）。
- 改编不改 canon：删减合并须在 adaptation 记录与原章映射；新设定不得回流 bible，除非经变更单。
- 输出格式预留给视频线（分镜脚本 Markdown/CSV），与音乐/视频工作流衔接时再定版。

## 10. 与 Yang 工作流衔接
小飞为大脑写作与审计，Paperclip 项目/审批跟踪，Windmill 节点打包发行；每任务后更新 Notion 出书文档（坑与成功经验）；成熟度记账，Yang 确认才放权。交付说明必须含：入口路径、如何预览、校验结果、剩余缺陷明说。

## 出处与协议（只借鉴结构思想，未复制代码/原文）
| 仓库 | LICENSE | 借鉴点 |
|---|---|---|
| ExplosiveCoderflome/ani-book-skill | Apache-2.0 | 长篇生产回路、连续性账本、审计修复、导出就绪章 |
| zenstory-ai/oh-story | MIT | 扫榜/拆文/细纲守卫、去AI味三层扫描 |
| PenglongHuang/chinese-novelist-skill | MIT | 三层递进问答定偏好、规划二次确认、自动校验修复 |
| danjdewhurst/story-skills | MIT | manuscript bible、reader panel 冷读思想 |
| kshanxs/book-writer-skill | MIT | Book Memory Bank、记忆更新协议、并行章审 |
| ThomasHoussin/Claude-Book | MIT | bible/characters/universe/style 分册、timeline 独立 |
| qiyan233/novelops-skill | MIT | 信息边界检查、状态提取入账、钩子压力复核、审计维度 |
| marmbiz/humanizer-de / F-DK/humanizer-de | MIT | 德语去AI五遍流程、false-positive 豁免、语域档案 |
| epictaste/claude-menschlich | MIT | 德语 AI 标记优先序、禁用模式表思想 |
| blader/humanizer（经 Wikipedia "Signs of AI writing"） | MIT | 英文模式分类：意义膨胀、AI 词汇、否定排比、三段式 |
