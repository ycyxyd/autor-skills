---
name: picture-book
description: 儿童绘本全流程：故事拆页、角色圣经、无字插画、版式合成、QA（含水印淘汰）、EPUB/印刷PDF、KDP/Google Play 发行包。Use for children's picture books. 整合自开源仓库（见出处），按 Yang 工作流改写。
---

# 儿童绘本 Skill（小飞版）

出处与协议：整合改写自 kangqiang1996-bot/picture-book-generator（MIT）、Hermess/picturebook-maker（无 LICENSE，仅借鉴版式思想）、ComposioHQ/awesome-claude-skills document-skills/pdf（Proprietary，仅借鉴工具选型，不复制文本）、glebis/claude-skills pdf-generation（MIT）、joshyattridge/amazon-kdp-skill（无 LICENSE，仅借鉴 dry-run 安全模式）、alchaincyf/huashu-design（MIT，版式设计）、taoxee/aigc-character-sheet（MIT，角色设定表）；GenielabsOpenSource/style-consistency-ai 为 PolyForm Noncommercial，只借鉴通用方法思想、不复制文本/代码，商用书慎用；Xuanwinnie/character-turnaround 无 LICENSE，只借鉴身份锚点思想。不整段复制原文。

**定稿状态（2026-12-28）**：本 skill 的版式设计、角色一致性与故事构图方法已在《小狐狸的柏林之旅》实验版全书验证（13 张全重绘+三语版式重做，自校验 41/41 通过），Yang 2026-12-28 00:07 确认满意，按验证方法定稿。后续绘本默认按此执行；新题材/新画风仍先出方向样张+试跑页给 Yang 选。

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
3. CSS 不外泄：EPUB 用外部 CSS 文件（style.css）链接、禁止内联 `<style>`（验证结论：内联样式会被部分阅读器当正文显示成乱码，CDATA 包裹也不保险）；逐页抽查渲染文本，正文不得出现 body{/font-family/#777 等代码乱码。
4. zip 完整性：mimetype 第一项且不压缩，zip test 无损坏。
5. 图片数与章节数一致，图片文件都在 manifest 内，无缺图/多图。
6. 元数据：标题/作者/语言/identifier/dcterms:modified 齐全。
PDF 校验：页数与预期一致、出血尺寸正确、字体已嵌入（pdffonts 查）、文字不溢出不压图、封面书脊计算正确。
交付动作：自己先打开预览逐页看一遍（至少封面+首/中/末页+随机页），或文本抽查每页；校验结果写进交付说明。校验不过先修再交付，修后重新全量校验（不只查改动处）。

## 版式设计（2026-12-27 整合 huashu-design，MIT，alchaincyf/huashu-design；Yang 新规矩：写书与做版的所有工作流都用）
定位：你是设计师不是排版程序员；产出要让人认不出是 AI 做的。只借原则不复制原文；其脚本不运行（只读研究，克隆在 ~/workspace/research/huashu-design）。
1. 窄桥（结果死线）：事实对、资产真、方向由 Yang 选、内容诚实、字读得见、交之前亲眼看过（渲染逐页抽查）。新书版式先出方向样张给 Yang 选，选定后一口气做完；Yang 说直接做完则跳过选择但自己仍比对候选。
2. 画面先行：先有图再排字。图是主角，字只占一角；该是图的地方放真图，不拿色块/emoji/占位顶替。图片保持原始宽高比，绝不拉伸压缩（方形图就按方形放，宁可留白）；裁切只许等比裁且不切主角与地标。
3. 一页一主角：每页只让一样东西出风头，其余安静。留白是构图不是内容缺席（吕敬人版心呼吸：天头小、地脚大、旁注栏、章节页大字+留白）。
4. 字体推理顺序：内容类型→语言构成→风格温度→最后字体名。字号音阶（绘本用 1.333 纯四度，标题明显跳出）；层级 ≤5 档。中文正文行长 22-38 字、行高 1.6-2.0（全线比西文高 0.2）；标题行高 1.3-1.4。
5. 中文排印：正文只在宋/黑/楷里选（绘本：标题思源宋体 Bold、正文思源黑体、拼音小字灰蓝弱化）；一页最多两个中文字体家族；fallback 链西文在前中文在后；中文无斜体（强调换字重/换楷体，禁 faux italic）；标点避头尾；中文 letter-spacing 正文 0-0.05em、标题 0，永不用西文负字距。
6. 色彩从题材长：说不出颜色是题材里的哪样东西，就是 AI 默认值。收敛到 2-3 个有彩色+中性色；强调色只用一处（如菲菲围巾天蓝作唯一强调，暖纸底+深墨棕字）。警惕 AI 默认外观（暖奶油+陶土、紫渐变、胶囊按钮、01/02/03 编号、全大写小标签）与模板装饰，能删则删。
7. 封面层级（Yang 2026-12-27 定）：标题最大，副标题紧随其下（标题下方位置是副标题，不是作者名）；作者名弱化到封面底部小字+版权页，禁止大字突兀。适读年龄/卖点小字一行。
8. 拼音对照（Yang 定）：一行拼音一行中文逐行（逐分句）对照，禁止整段拼音在上整段中文在下；分句拆行每行 ≤16 字保证拼音/中文各占一行；多音字按句意校（柏林 bó、数 shǔ、睡着 zháo）。
9. 文字完整性：布局先算预算（图高+标题+行数×行高 ≤ 页高-安全边距），断言防溢出；文字不许裁切，超了就缩图/缩字号/分页，绝不让字消失（第四章少"来"字教训）。
10. EPUB 样式：用外部 CSS 文件（style.css）链接，禁止内联 <style>（阅读器会把 CSS 当正文显示成乱码）；img{width:100%;height:auto} 保比例。
11. 评审自查（6 维度简化）：概念/层级/细节/功能/创新+哲学一致；交付前渲染成图逐页打开看，先改最伤的结构问题，再改手艺；改完再截再看。

## 角色一致性+故事构图（2026-12-28 定稿，《小狐狸的柏林之旅》实验验证，Yang 满意）
Yang 硬要求（违反即淘汰重出）：人物一致性必须遵守（第9章菲菲变仓鼠样教训）；整套服装或真实动物无衣、禁止只穿上衣没裤子；人物落地站稳（第6章悬空、施普雷河站水里教训：地面接触+接触阴影+正确比例）；禁止游客自拍构图（视线朝故事对象、做动作与场景互动，背影/侧面/坐姿/指路/远景多样，像绘本叙事）；地标一眼可辨认并占显著位置；故事内容与插画图文契约一致。
研究来源（只读，不运行脚本）：GenielabsOpenSource/style-consistency-ai（PolyForm Noncommercial，只借鉴方法思想）、taoxee/aigc-character-sheet（MIT，三视图+六表情+配色板）、Xuanwinnie/character-turnaround（无 LICENSE，只借鉴身份锚点思想）、MengTo/Skills、qu-skills/superpowers、Saeyeon-developer/character-design-sheet。

### 验证过的出图管线（本地 ComfyUI SDXL，V100）
1. 角色视觉锚点 YAML 先行（每角色一份，随书保存，如 book_redesign/anchors.yaml）：`anchor_prompt`（物种/毛色分布/耳尾/固定整套服装/配饰/头身比）原样拼接、只换动作/表情/景别/光影，禁止同义改写锚点；`palette` 色号（毛色/上衣/裤子/围巾等）；`locked_props`；`never_change`（一条尾巴、两只耳、整套服装、非人类等）。风格锚点单独一份（画风/纸纹/光线/叙事构图/落地阴影），负面词单独一份。
2. 母图优先于文字：先出角色设定表/定妆母图（正/侧/背/表情，Yang 确认），**母图必须抠成纯色底**再用——带背景的母图会污染姿势图。场景人物图用 IPAdapter 挂载纯色底母图锚定身份，**权重 0.42 为验证最优点**（0.6 会复制母图正面站姿、变自拍感；太低则身份漂移）。不用上一张分镜图接力垫图（逐代漂移）。
3. 两段式合成（单图直出人物过大+地标弱，已淘汰）：① 人物姿势图（IPAdapter 锚定+锚点 prompt+本章动作/视线方向，纯色/简单背景）与地标背景图（纯场景、多 seed 挑图）分别生成；② rembg 抠人物合成到背景前景，人物占比宁小勿大（绘本叙事感），脚下加接触阴影落地，比例与地标协调；③ RealESRGAN x2 放大至 2048px。SDXL 文字绑色弱（围巾/毛衣颜色互换）靠母图锚定解决，不靠堆 prompt 权重。
4. 故事构图 prompt 规则：每章先写分镜一句话（谁、在哪、做什么、看什么），视线朝故事对象；负面词必含 looking at camera, posing for photo, tourist selfie, floating, flying, levitating, no shadow, extra limbs/tail/ears, human, hamster, shirt only/no pants, text, watermark 等。姿势全书排布多样化，不连续同角度。
5. 候选与验收：每章候选 ≥4 张选最优；逐张按清单验收——毛色分布/服装主色与整套/标志配饰/不对称特征/耳尾肢体数/视线方向/落地阴影/地标可辨认/无水印无字/图文契约。漂移只重出单张，不在后续图迁就错误。残余瑕疵如实记录交付说明（如视线偏镜头、道具不明显），由 Yang 决定是否单章重出。
6. 阶梯原则：最简单修复先行（纠偏词→母图 IPAdapter→数据集→管线→LoRA），上一级不够才升级。模型淘汰记录：Animagine XL 把狐狸变人形，已淘汰不用。
7. GPU 纪律：生图前 mode-strata-stop 释放显存给 ComfyUI，完事停 ComfyUI、mode-strata-gpu 恢复；大模型只放持久 /mnt 目录。

### 自校验门（定稿，validate 脚本全量跑）
交付/上传前跑 validate 脚本（参考 book_redesign/validate.py，《小狐狸》41 项全 PASS 为样板），任一 FAIL 先修再交付、修后全量重跑：
- 三语 EPUB 各查：zip 完整、mimetype 首项未压缩、nav 恰好一个且 properties="nav"、cover-image 标记、图片数=13（封面+12章）且都在 manifest、无内联 <style>/CSS 代码外泄、封面副标题与作者小字存在。
- 中文版加查：拼音逐行对照 pair 结构、关键句完整（如第四章末字"来"）。
- PDF 各查：页数、页面尺寸（含出血）、字体嵌入（pdffonts yes yes yes）、pdftotext 无 CSS 乱码、副标题/关键句完整。
- 封面 JPG 查尺寸（KDP 电子书 1600×2560，三语各一张）。
- 脚本之外再渲染逐页抽查（封面+首/中/末+随机页），校验结果写进交付说明。
