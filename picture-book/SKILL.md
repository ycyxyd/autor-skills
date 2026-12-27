---
name: picture-book
description: 儿童绘本全流程：故事拆页、角色圣经、无字插画、版式合成、QA（含水印淘汰）、EPUB/印刷PDF、KDP/Google Play 发行包。Use for children's picture books. 整合自开源仓库（见出处），按 Yang 工作流改写。
---

# 儿童绘本 Skill（小飞版）

出处与协议：整合改写自 kangqiang1996-bot/picture-book-generator（MIT）、Hermess/picturebook-maker（无 LICENSE，仅借鉴版式思想）、ComposioHQ/awesome-claude-skills document-skills/pdf（Proprietary，仅借鉴工具选型，不复制文本）、glebis/claude-skills pdf-generation（MIT）、joshyattridge/amazon-kdp-skill（无 LICENSE，仅借鉴 dry-run 安全模式）。不整段复制原文。

## 铁律（第一版失败教训）
1. 人物一致性靠流程不靠运气：先角色圣经+角色设定图，Yang 确认后才出内页；禁止 13 张并行盲生。
2. 水印图一律淘汰重生，绝不交付/上架。生图 prompt 必须含 no watermark, no logo, no text, no signature；QA 逐张放大看四角与画面内。
3. 无字插画：正文/拼音/页码后期矢量合成，模型不写汉字（封面短标题也优先后期排版，避免错字）。
4. 分辨率门槛：电子书内页图 ≥1600px 长边，印刷 ≥300dpi（8.5in 方形需 2550px）。512px 只算草稿。
5. 发行分阶段放权：新类型人工把关，连续 3 版无问题且 Yang 确认后才可 AI 自动发布；出问题计数清零。

## 适龄与插画密度（Yang 标准）
- 2-4 岁：每页/每跨页一图，每页 ≤2 短句，大字。
- 4-8 岁：每页一图，24-32 页，每页 2-4 句。
- 8 岁+：每章一图起，文字为主。

## 流程（节点式，对应 Windmill f/book/*）
1. 选题/故事问题：一句话主题、主角愿望-阻碍-转折-结尾、家长购买理由。Gate: Yang 确认。
2. 逐页计划：每页一个动作/情绪、显示文字、上一页状态→本页动作→下页钩子、图文契约（文字提到的可见物画面必须有）。
3. 角色圣经：物种/年龄感/体型轮廓/毛色/固定服装配饰/表情/肢体规则（几只手、左右手分工）/不能改变项；场景锚点每场景 3-5 个固定物（外观+位置）；道具状态跟踪。低龄 1 主角+≤2 配角。
4. 角色设定图：先生成主角定妆图（正面/侧面/表情），QA 通过、Yang 确认后锁定为参考图；后续每页 prompt 重复圣经关键字段（不写"同一个角色"），有参考图能力的生图节点传参考图。
5. 试跑：封面+1 张关键内页先行，QA 不过只修这两页；通过再出其余页，逐页或小批（≤4）生成、逐页 QA，不整本并行盲生。
6. 生图优先级：ComfyUI 本地 > FreeLLMAPI > FCC > Codex > Claude。注意：ComfyUI 需装 SDXL/Flux 类文生图模型（现只有 H3 视频模型）；FreeLLMAPI 有水印/512 风险，须过 QA 门；GPU 与 strata 串行。
7. 版式合成（后期）：版式节奏不要每页同一模板——底部故事卡/全幅字幕条/漂浮文字云/左侧文字栏/顶部标题+底部旁白/无字页，按页面动作选；长文用底部卡或左栏；情绪高潮可用无字页。文字条避开主角脸与关键道具；拼音逐字 cell 对齐（拼音上/中文中/英文下），多音字按句意。
8. QA 门（逐页，不过重生该页）：角色一致（毛色/服装/配饰/比例）、无水印/logo/乱码字、肢体数量正确、图文契约、动作不看字能懂、适龄安全、分辨率达标、文字不重叠不压图。返工一次只改一个变量，版本命名 -v2 不覆盖。
9. 成品导出：
   - EPUB：封面页+序言+内页图+文字，校验图片数与 zip 完整。
   - 印刷 PDF（ReportLab 精确坐标）：默认开本 8.5×8.5in 方形；出血 0.125in（页面 8.75×8.75in），安全边距 ≥0.25in，文字/页码离裁切 ≥0.375in；中文字体注册 TTF/OTF 并嵌入；内页/封面（书脊按页数算）/校样 contact sheet 分开出。pandoc+xelatex 只适合纯文字书，不适合绘本拼版。
   - 元数据包：KDP 7 关键词/分类/简介/定价（Buchpreisbindung）、Google Play Books、AI 申报文本。
10. 发行：默认 dry-run/人工手点（KDP 向导填表、上传、定价、Publish 分开确认，publish 需 Yang 明确指令；一次一本不并行）；成熟放权后才自动。税务/银行/KYC 永远 Yang 本人。

## 默认值（Yang 未指定时）
开本 8.5×8.5in 方形；语言：中文正文+拼音（4-8 岁识字卖点），德语版作第二版（柏林题材本地市场），英文可选；页数 24 页内页+封面；画风温暖水彩、纸纹、柔和色彩，一本书只用一种。

## 保存结构
storybook/<slug>/{00-brief,01-character-bible,02-page-plan,03-cover-plan}.md, prompts/page-XX.md, images/{00-cover,01..}.png, print/*.pdf

## 写作层（2026-12-27 整合：book-writer/story-skills/fiction-prose-style/avoid-ai-writing-multilingual，均 MIT）
两步分离：第一步写作定稿，第二步才排版拼版；不要一边改韵脚一边改版式。
1. 母本先行：中文版以中文母本为准；英文版用 book-writer 儿童书法（2-9岁、押韵朗读体可选、每跨页一个动作、refrain 重复句）；德语版从母本本地化，不直译。
2. Book Memory Bank：每本书维护角色/场景/伏笔/已用 refrain 的记忆文件，跨会话先读再写；角色与伏笔一致性检查在定稿前过一遍。
3. 冷读：定稿前以陌生家长视角朗读一遍，标拗口/无聊/看不懂；押韵体查韵脚与重音，朗读一口气顺。
4. 德语本地化去AI味（kinderbuch 档案）：清抽象套话（Herausforderung/Potenzial/vielfältig/ganzheitlich）、名词化（in der Lage sein→können）、书面过渡词（Darüber hinaus→Und/Dann/Aber/Plötzlich）、hedge（kann dazu beitragen→直接写结果）、Tauchen wir ein 开场禁用；具体化=可画的动作与声音（拟声词 Hup! Bum!）。豁免：重复、refrain、三段式、短碎片、互动问句（Hörst du das?）是绘本功能，保留；角色称呼全书一致不轮换同义词。动词靠前，避免长句动词括号拖尾。改完第二遍朗读复查。
5. 法语版校对（proofreader-fr）：性数配合、标点前不换行空格、« » 引号、tu/vous 一致；有意重复只提示不动；校对是手术不是重写。
6. 排版注意：德语 ä/ö/ü/ß、法语重音符须确认嵌入字体字形完整；德语长复合词给文本框留宽，必要时拆行点预设；英文母本定稿后再翻，翻译不改页数结构（每跨页文字量相近）。
7. 小狐狸多语路线：中文+拼音版先行 → 德语版（柏林本地市场，kinderbuch 档案本地化+朗读复查）→ 英文版（押韵或散文二选一，Yang 定）。

## 交付前自校验（2026-12-27 小狐狸 EPUB 乱码教训，强制门）
背景：中文 EPUB 缺 nav 目录项被 Google Play 处理拒绝；CSS 样式代码外泄到正文，每页出现 `body{font-family...}` 乱码，Yang 预览时才发现。交付前必须自己校验，不把未校验文件给 Yang、不上传未校验文件。
EPUB 校验清单（脚本自动查 + 抽查）：
1. nav：manifest 含 nav.xhtml 且 properties="nav"，恰好一个；spine/目录链接可达。
2. cover-image：封面图 manifest 项 properties="cover-image"，封面页存在。
3. CSS 不外泄：所有 `<style>` 内容 CDATA 包裹 `<style><![CDATA[...]]></style>`；逐页抽查渲染文本，正文不得出现 body{/font-family/#777 等代码乱码；无嵌套 style 标签。
4. zip 完整性：mimetype 第一项且不压缩，zip test 无损坏。
5. 图片数与章节数一致，图片文件都在 manifest 内，无缺图/多图。
6. 元数据：标题/作者/语言/identifier/dcterms:modified 齐全。
PDF 校验：页数与预期一致、出血尺寸正确、字体已嵌入（pdffonts 查）、文字不溢出不压图、封面书脊计算正确。
交付动作：自己先打开预览逐页看一遍（至少封面+首/中/末页+随机页），或文本抽查每页；校验结果写进交付说明。校验不过先修再交付，修后重新全量校验（不只查改动处）。
