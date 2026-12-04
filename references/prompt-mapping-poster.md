# 海报 / 平面设计域映射

> 命中场景：用户说海报、招贴、poster、主视觉、KV、宣传图、活动图、banner、封面设计、平面设计、展板、易拉宝等。
> 本文件在 `CLARIFY` / `COMPOSE` / `NEGATIVE` / `VERIFY` 按需加载。命中本域时绘图通用规则仍生效，但槽位顺序以本文件为准。

---

## 1. 域判定与权重

- 海报是绘图域的子类，但不是「普通图 + 海报风格词」：它有明确的信息传达目标，版式本身是内容。
- 命中本域后权重顺序改为：**主视觉与产品呈现 → 标题文案 → 信息层级 → 版式构图 → 字体气质 → 色彩 → 画幅与投放用途 → 光影 → 镜头/角度 → 情绪 → 背景**。
- 镜头/角度仍必填，但排在版式之后；不得用「电影感镜头」覆盖排版逻辑。
- **人物反光绝对规则同样生效**：海报主视觉含真人 / 模特 / 手持人物时，按 `prompt-quality-rules.md` §3.8.1 无条件执行——皮肤与衣物哑光零镜面，反向排人像反光崩点；玻璃态 / 高光材质只作用于产品与道具，不得转移到人物身上；用户明确要水光并经 A/B 提示选 A 是唯一例外。**人物佩戴的饰品属道具层**：金属 / 宝石高光可落在饰品本体，但不得转移到人物皮肤与衣物，正向分两句写；按 §3.19 与 `accessories-guide.md` 处理。
- 海报的「高级感」来自版式秩序、字体气质、信息层级与留白，不是靠光影和画质词堆砌。
- 若用户只要一张好看的图、没有信息传达目标，不按本域处理。

---

## 2. 必填槽位与专业词表（7 项）

### 2.1 主视觉与产品呈现

- **定义**：画面核心主体是什么，产品（若有）以什么形态出现。
- **判据**：须明确到「主体 + 呈现方式 + 动作/呈现状态」，只写「产品」「产品居中」不算可编译；运动主体写动作过程（起势→进行→余势），静态产品写悬浮角度 / 朝向 / 光线扫过至少两项，见 `prompt-quality-rules.md` §3.10。
- **呈现方式枚举**：正面透明底实物图 / 场景中的产品 / 产品局部特写 / 手持使用图 / 无产品（纯概念主视觉）。
- **为什么必须问**：同一产品用实物图还是场景图，版式和留白完全不同；上一版用什么不能作为本版依据。
- **追问**：「这次产品怎么出现？正面透明底实物图 / 放在场景里 / 局部特写 / 不出现产品做纯概念主视觉？」
- **专业词**：`product hero shot`, `front-facing product photo`, `isolated product on transparent background`, `clean cutout`, `product in context`, `lifestyle product shot`, `macro product detail`, `floating product`, `three-quarter product view`, `product on pedestal`, `handheld product shot`, `exploded product view`, `product silhouette`, `conceptual key visual (KV)`

### 2.1.1 锚点展开（用户点名主体时，先于本节呈现方式）

> 「生成一个美女宣传喇叭的海报」有两个锚点——美女（人物）、喇叭（产品）。只问「产品怎么呈现」会把两个重点锚点的长相全跳过。锚点定义、判据与闸门见 `prompt-quality-rules.md` §3.13；本节只给海报域的落盘维度。

- **识别**：`CAPTURE` 时从用户原话拆出全部具象锚点，逐个登记 `intent.anchors`（`name` 逐字、`type`、`source: user`）。海报常见锚点：人物/模特、主推产品、品牌 logo、地标。「高级感/科技感」不是锚点。
- **逐锚点必问维度**（每个锚点单独一项，缺哪项问哪项，用户原话已说清的不重复问）：
  - **人物 / 模特**：**国别 / 地域（必问、固定 10 候选、不默认欧美，按 §3.23 与 `nationality-guide.md`；风格词不等于国籍）**、身份与气质、年龄感、五官、**发型与发色、**穿搭八维（A 风格 / B 套装构成逐件 / C 廓形版型 / D 领口袖型衣长 / E 面料 / F 颜色 / G 图案装饰细节 / H 穿着状态；用户说的每件衣服与每处细节全部逐条原样落盘，不许挑几项收工，见 `clothing-guide.md` §2 与 §3.25；衣服与妆容 / 发型 / 饰品按该文件 §4/§5 成套联动，四视图 / 多场景按其 §7/§8）**、身材三轴（A 胖瘦量级：瘦削/匀称/结实/丰腴；B 体型分布：S 型/漏斗/梨/苹果/矩形/倒三角；C 身材比例：写实 7 头身·五五 / 时尚 8 头身·四六 / 超模 9 头身·三七，接 §3.18 与 `body-proportions.md`）、穿搭（款式/颜色/材质）、状态神情（放松/紧绷/慵懒/专注）**、姿态动作、表情视线、皮肤衣物哑光（接 §1 人物反光绝对规则）、**皮肤质感与年龄档（青年光滑细腻 / 中年自然纹理 / 中老年岁月质感；青年档不写斑、痣 1–2 颗、青筋极轻微或不写，接 `prompt-quality-rules.md` §3.8.2）**、**脸型（鹅蛋/瓜子/方/圆/长/菱形）+ 辨识度维度（模特脸/高级脸拆骨相/眼距/唇形/记忆点等 ≥2 项，接 §3.16 与 `beauty-details.md`）、**饰品（必问戴不戴；戴则品类 / 款式 / 材质 / 光泽，按衣服 / 身份 / 性格 / 人物特征四轴核对搭配；饰品高光只落本体、人物皮肤衣物仍哑光，接 §3.19 与 `accessories-guide.md`）**。这几项在**同一人物锚点槽内一次结构化追问**，只合并 12 问计数、不合并发问轮次——**逐子项问、一次一个**，只列当前缺失项；**痣不进追问清单**——用户点名（要不要 / 位置 / 大小 / 颜色 / 数量）逐字照办，未点名则由 Agent 按 `beauty-details.md` §1.1 判定点不点与四要素、明细写一句依据标 `agent_decision`；「有特色」不等于必须点痣。观感项不得用「典型模特 / 场景标配 / 通用网红脸」脑补，Agent 不替用户裁决脸型与身材三轴，长腿档反向禁排 `elongated limbs`，见 `prompt-quality-rules.md` §3.14 ① / §3.18 与 `prompt-mapping-drawing.md`「人物外观 → 专业词」。
  - **产品 / 物品**：品类型号、外形轮廓、颜色、材质与表面质感、尺寸相对关系。产品外观属观感项，不得用「标准喇叭/常见产品图」脑补，答不出给具象候选或要参考图。
  - **品牌符号 / 地标**：具体名称与长相、品牌色、出现形态；没给名称就问，不擅自编 logo。
- **锚点关系**：主次（谁是第一焦点、谁陪衬）、相对位置、人物与产品如何互动（手持/并肩/产品在前人物在后）——这一项决定 §2.3 信息层级，但不能替代每个锚点各自的具体描述。
- **人景呼应（画面有环境 / 布景时并入背景槽位一次追问）**：产品 / 人物与背景的色彩呼应或对比、质感呼应、环境光落点（人物皮肤衣物仍哑光）、道具连接、主次占比档、前中后景层次，至少一项写进正向与明细；只写「产品居中 / 人物在场景里」不算填完。见 `prompt-quality-rules.md` §3.14 ②。
- **视觉参数组合**：视角 / 焦段 / 光位 / 色彩档的「参数→效果」见 `visual-parameters.md`；用户说「冲击力 / 高级 / 电影感」却没给参数时走候选批次让用户选，不自行拍板；海报的版式逻辑优先于镜头逻辑，但镜头仍必填。见 `prompt-quality-rules.md` §3.15。
- **落盘**：中文明细每个锚点各占一行「锚点·<name>」写明具体属性，再写「主视觉与产品呈现」行说明呈现方式与排布；两者缺一不可。`intent.essentials` 对应锚点项每轮漂移检查核对，锚点被替换/弱化/只留其一即修正草稿。
- **缺陷判定**：任一锚点在正向 Prompt 与明细里只有名字或位置词、没有自己的具体描述，判未填完，回 `CLARIFY` 补问，VERIFY 第 21 条检查。

### 2.2 标题文案

- **定义**：主标题、副标题、口号的**逐字内容**。
- **判据**：用户没给文字时追问，不得擅自编造；用户说「按主题你来拟 / 你决定」视为授权，可自拟后写进 Prompt。「标题写点吸引人的」不算可编译。
- **文案内容与来源**：本节只管「逐字入画 + 乱码 A/B」；**文案从哪来、品牌上下文、不同载体的话术与排版差异、真实不夸张的尺度判据**见 `references/copywriting-guide.md` 与 `prompt-quality-rules.md` §3.17。代写前必问品牌上下文六项（用户已给则复用）、先定载体再写文案、拟好逐字给用户确认，品牌名/认证/数据不许编。
- **默认：文字进入画面**。用户要文字时把文案原样写进 Prompt，让模型结合画面整体理解把文字拼进最终画面。Skill 不禁止模型生成文字，也不因「可能乱码」预先把文字改成留白。
- **2.2.1 平台文字风险与用户选择**：MJ / SD / FLUX / 可灵 / 即梦生成的中文文字确实可能乱码。这是**风险提示，不是删除理由**：
  - 出稿前在中文明细提示「该平台生成文字可能乱码」，并给两个选项：**A 让模型直接生成文字**（画面完整，字形可能不准）；**B 预留文字区域、后期排版**（文字准确，画面留白）。**默认按用户原始要求走 A**；只有用户明确选 B 才改成留白方案。
  - 用户没回应风险提示时，不擅自改方案、不默默咔掉文字，维持 A，或在 `CONFIRM` 阶段再问一次。
  - 用户明确选 B 时，Prompt 写 `clear empty space reserved for headline`，明细标注「文字后期排版」。
  - 只有用户明确说「不要文字 / 纯画面」时，才把文字整表构件记为显式排除项。
- **追问**：「标题用哪几个字？主标题、副标题分别是什么？还没定也可以说『按主题你来拟』，我写进 Prompt 让模型一起出。」
- **专业词**：`headline hierarchy`, `text-safe area`, `headline alignment`, `type scale contrast`, `integrated typography`, `lettering in scene`, `on-image headline`；`reserved headline space` 仅用户选后期排版时使用。
- **构件清单**：正文、CTA、时间地点、logo、二维码、版权行等见 §2.9。

### 2.3 信息层级

- **定义**：主标题 / 副标题 / 产品 / 辅助信息（日期、地点、logo、二维码）的视觉优先级。
- **判据**：须给出顺序并指明第一视觉焦点，如「主标题 > 产品 > 日期地点 > logo，第一眼看到产品」。
- **追问**：「第一眼要看到什么？产品 / 主标题 / 人物脸？第二层放什么？」
- **专业词**：`clear visual hierarchy`, `primary / secondary / tertiary information tiers`, `dominant headline`, `secondary supporting text`, `single focal point`, `subordinated supporting elements`, `reading order`, `contrast-driven emphasis`, `hierarchical scaling`, `controlled information density`, `visual entry point`

### 2.4 版式构图

- **定义**：对齐方式 + 留白比例 + 视觉动线，三者齐全。
- **对齐枚举**：居中对称 / 左对齐网格 / 右对齐 / 对角线动线 / 杂志式非对称 / 上下分区。
- **留白枚举**：紧凑（<20%）/ 平衡（20–40%）/ 大量留白（>40%）。
- **追问**：「版式走居中对称、左对齐网格，还是杂志式非对称？留白要多（>40%）还是平衡（20–40%）？视觉动线从上到下还是对角？」
- **专业词**：`baseline grid`, `modular grid`, `column grid`, `golden ratio grid`, `centered symmetry`, `left-aligned grid`, `editorial asymmetric layout`, `Gutenberg / Z-pattern flow`, `F-pattern reading flow`, `diagonal visual flow`, `Gestalt proximity`, `figure-ground relationship`, `macro negative space`, `generous negative space`, `balanced whitespace`, `tight composition`, `rule of thirds`, `asymmetrical balance`
- **流派补充**：选定设计流派后，从 §2.8 取对应的网格与动线词，不要只写流派名。

### 2.5 字体气质

- **定义**：标题字风格类别 + 字重 + 字距 + 字号层级。
- **判据**：至少给出风格类别；字重、字距、字号层级未指定时按场景标配补全并登记 `assumptions`。
- **枚举**：无衬线现代 / 衬线典雅 / 粗黑力量 / 手写温度 / 展示装饰体 / 等宽科技 / 板衬线 / 哥特体。
- **专业词**：`geometric sans-serif`, `grotesque sans-serif`, `elegant serif`, `slab serif`, `heavy condensed sans`, `handwritten script`, `decorative display type`, `monospace typeface`, `blackletter`, `font weight hierarchy`, `type scale / font size contrast`, `tight letter spacing (tracking)`, `generous line height (leading)`, `deliberate font pairing`
- **注意**：Prompt 里写的是气质，不是字体文件；用户有品牌字体时必须提供名称并原样保留。

### 2.6 色彩

- **定义**：主色 + 辅色 + 强调色，以及对比度策略。
- **判据**：三色齐全；品牌色必须由用户给出，不得推断。
- **专业词**：`limited color palette`, `monochromatic palette`, `analogous color scheme`, `complementary palette`, `split-complementary palette`, `triadic palette`, `high-contrast duotone`, `monochrome with single accent color`, `muted pastel tones`, `bold primary colors`, `high-key palette`, `low-key palette`, `brand color (user-provided)`
- **印刷例外**：投放媒介为印刷时，CMYK 相关取值只进明细，不进生图 Prompt（见 §2.10）。

### 2.7 画幅与投放用途

- **定义**：输出比例 + 投放媒介；媒介决定安全边距与分辨率。
- **媒介枚举**：屏幕（社媒 9:16 / 1:1 / 4:5，网页 16:9）/ 印刷（A3、A4、50×70cm 海报、80×200cm 易拉宝）/ 户外大牌。
- **追问**：「这张图用在哪？手机社媒 / 网页 / 印刷海报 / 户外展板？按什么比例？」
- **专业词**：`vertical poster format`, `3:4 social poster`, `4:5 feed post`, `9:16 story format`, `1:1 social square`, `16:9 web banner`, `A4 / A3 portrait`, `A2 portrait`, `50×70cm poster`, `70×100cm print poster`, `80×200cm roll-up banner`, `billboard format`, `safe margin for print`, `bleed area`

---

### 2.8 海报设计流派表

流派是「高级感」最直接的抓手，但**只写流派名等于没写**：必须同时落至少一条版式特征和一条字体或色彩特征，否则按具体性闸门退回补全。

| 流派 | 版式特征 | 字体特征 | 色彩特征 | 英文触发词 | 适用 |
|------|---------|---------|---------|-----------|------|
| 瑞士国际主义 | 严格网格、不对称、左对齐、大留白 | 客观无衬线、字重克制 | 黑白 + 单一强调色、高对比 | `Swiss International typographic style`, `grid-based asymmetric layout`, `Helvetica-style sans-serif` | 品牌、展览、信息型海报 |
| 包豪斯 | 几何块面构成、非对称平衡 | 几何无衬线、粗细对比 | 红黄蓝原色 + 黑白 | `Bauhaus poster`, `geometric primitives`, `primary color blocks` | 设计、教育、艺术活动 |
| 构成主义 | 对角线动线、斜置文字、强动感 | 粗黑无衬线、大字号的倾斜排版 | 红黑为主、高对比 | `Russian Constructivist poster`, `diagonal composition`, `rotated bold typography` | 宣言、演出、政治/社会议题 |
| 装饰艺术 | 对称、几何边框、放射状、阶梯形 | 细长装饰体、几何描边 | 黑金、宝石色、金属光泽 | `Art Deco poster`, `symmetrical geometric ornament`, `sunburst motif`, `metallic gold linework` | 婚礼、晚宴、奢华品牌 |
| 波普艺术 | 大胆重复、漫画式、半调网点 | 粗圆体、拟声词化标题 | 高饱和撞色、平涂 | `Pop Art poster`, `halftone dots`, `bold flat colors`, `comic-style lettering` | 快消、潮牌、年轻活动 |
| 极简主义 | 元素极少、大留白、单一焦点 | 简洁无衬线、宽松字距 | 单色 / 近单色 + 一处强调 | `minimalist poster`, `extreme negative space`, `monochrome palette with single accent` | 高端品牌、画廊、概念展 |
| 孟菲斯 | 几何拼贴、波浪线、棋盘格、 playful | 夸张混搭、多字体并置 | 粉彩撞色、图案化 | `Memphis design poster`, `playful geometric shapes`, `pastel color blocks`, `checkerboard pattern` | 创意市集、儿童、音乐节 |
| 国潮 / 中国风 | 传统纹样 + 现代网格、竖排、印章 | 书法 / 宋体与现代黑体结合 | 中国红、墨黑、金、青绿 | `Guochao poster`, `Chinese traditional motifs`, `seal stamp accent`, `vertical typography`, `vermilion and ink palette` | 节庆、文旅、国货品牌 |
| 复古未来 / 蒸汽波 | 透视网格、故障、拼贴 | 宽体、渐变字、假名混排 | 粉紫青、霓虹渐变 | `vaporwave poster`, `retro perspective grid`, `neon gradient` | 音乐、夜生活、潮流展 |
| 新粗野主义 | 粗边框、直接、原始、高对比 | 粗体 / 等宽、超大字号 | 黑白 + 单一亮色 | `neo-brutalist poster`, `thick borders`, `raw high contrast`, `oversized monospace type` | 独立品牌、街头、宣言式活动 |
| 侘寂 / 日式极简 | 不对称、自然留白、低密度 | 细体、竖排、弱对比 | 大地色、墨色、纸白 | `wabi-sabi poster`, `soft negative space`, `earth tone palette`, `subtle vertical typography` | 茶道、书店、生活方式 |
| 酸性设计 | 扭曲流体、金属质感、超现实拼贴、突破网格 | 变形字、流体字、实验性排版 | 荧光绿/紫/银、液态金属渐变 | `acid design poster`, `liquid metal type`, `distorted experimental typography`, `acidic fluorescent gradient` | 音乐节、潮牌、数字艺术展 |
| Y2K / 千禧复古 | 高饱和拼贴、未来主义、窗口与气泡元素 | 圆润粗体、光泽立体字、混排 | 银、荧光粉蓝、糖果色 | `Y2K poster`, `chrome bubble typography`, `glossy futuristic shapes`, `candy-color palette` | 潮流品牌、快消、年轻活动 |
| 极繁主义 | 元素密集、装饰堆叠、丰富图案 | 多字体混排、装饰字 | 高饱和多色、繁复图案 | `maximalist poster`, `ornate dense composition`, `eclectic pattern layering`, `multiple typeface mixing` | 时尚、艺术展、节庆 |
| 3D 黏土 / 毛绒 | 中心大字 + 立体柔软主体、玩具感 | 圆润 3D 立体字 | 马卡龙、粉彩、柔和渐变 | `3D clay poster`, `soft plush 3D lettering`, `claymation texture`, `pastel gradient` | 亲子、玩具、生活方式、可爱风品牌 |
| 玻璃态 / 新拟态 | 卡片层叠、半透明磨砂、柔和投影 | 简洁无衬线、字重克制 | 低饱和灰蓝/米白、微弱高光 | `glassmorphism poster`, `frosted glass panels`, `soft neumorphic shadows`, `muted pastel palette` | 科技产品、App、金融、极简品牌 |
| 杂志拼贴 / 手工混合 | 撕纸、错位的影像拼贴、裁剪感 | 字体大小强对比、剪报字 | 新闻纸、黑白 + 一处亮色 | `zine collage poster`, `torn paper cutout`, `ransom-note typography`, `newsprint texture` | 独立杂志、音乐、亚文化、艺术活动 |

- 用户点名流派 → 原样保留流派名并按本表补全特征；用户说「高级一点」但没点名 → **从本表筛出可用池后固定抽满 10 个候选流派（仅池子客观不足才给实数、不排序、末尾固定「换一批」）让用户选，不静默替用户定流派**；用户说「换一批 / 都不行 / 再来几组」→ 按候选批次规则排除已展示项后重抽下一批，见 `question-playbooks.md` §1.2。
- 用户点名的流派与版式/字体/色彩要求冲突时，以用户显式要求为准，流派退为背景参考并登记 `assumptions`。

---

### 2.9 信息构件清单

信息层级槽位须明确「有哪些构件、各自放在哪、第几层」。用户没提到的构件不主动添加；用户要了但没给内容的，按 §2.2 处理（不编造文字）。

| 构件 | 英文词 | 常见排版位置 | 默认层级 |
|------|--------|-------------|---------|
| 主标题 | `headline`, `main title` | 视觉焦点区，上 1/3 或中心 | 一级 |
| 副标题 | `subhead`, `subtitle` | 紧贴主标题下方 | 二级 |
| 口号 / 标签语 | `tagline`, `slogan` | 主标题下或画面底部 | 二级 / 三级 |
| 正文 | `body copy` | 中部栏内或下方信息区 | 三级 |
| 行动号召 | `call-to-action (CTA)` | 底部或右下角，需醒目 | 三级但高对比 |
| 时间地点 | `date & venue`, `event details` | 底部信息栏 | 三级 |
| 品牌标识 | `logo`, `wordmark` | 顶部或角落固定位 | 品牌位，不参与层级排序 |
| 二维码 | `QR code` | 右下角留白区，四周留静区 | 功能位 |
| 版权 / 法律声明行 | `copyright line`, `legal line` | 最底部小字 | 四级 |

- logo 与二维码属于**固定位构件**，位置由用户或品牌规范决定，不得为了版式美观挪动；用户没给位置时追问。
- 用户明确「不要文字 / 纯画面」时，整表构件记为显式排除项，直接进入反向词。

---

### 2.10 制作输出参数：进 Prompt 与只进明细

海报同时存在「生图 Prompt」与「后期制作参数」两层。混淆会让 Prompt 塞满模型无法执行的数值词，或漏掉真正影响观感的材质词。

| 参数 | 取值参考 | 进生图 Prompt？ | 说明 |
|------|---------|----------------|------|
| 分辨率 / DPI | 屏幕 72 / 144 PPI，印刷 300 DPI | **否**，只进明细 | 制作参数，模型不执行；交付时写明 |
| 出血 bleed | 通常 3mm | **否**；需要预览留边时写 `bleed area` | 精确数值只进明细 |
| 安全边距 safe margin | 关键内容距裁切边 ≥5mm | 可写 `safe margin for print` | 只写概念，不写毫米数 |
| 色彩模式 | 屏幕 RGB，印刷 CMYK | **否**；质感可写 `CMYK print look` | 精确模式只进明细 |
| 纸张 / 承印材质 | 铜版纸、哑粉纸、艺术纸、牛皮纸 | **是** | 写材质质感词：`matte coated paper texture`, `uncoated paper grain` |
| 烫金 / 压印 | 烫金、烫银、凹凸压印 | **是**，仅用户要求时 | `gold foil stamping`, `embossed detail`；模型表现不稳，须标注需后期确认 |
| 表面光泽 | 亮光 / 哑光 / 丝光 | **是** | `glossy finish`, `matte finish`, `satin finish` |
| 印刷网点 | 半调、网屏 | **是** | `halftone texture`, `screen-print grain` |

- 判断原则：**能被画面看见的（材质、光泽、网点、烫金外观）进 Prompt；只存在于制作流程的数值（DPI、出血、CMYK 模式）进明细**。
- 印刷类投放（易拉宝、展板、海报）必须在明细里补齐 DPI / 出血 / 安全边距 / 色彩模式四项；屏幕投放只补分辨率与比例。
- 烫金、压印等后工艺在生图模型中表现不稳定：即使用户要求，也要在明细标注「观感示意，最终以打样为准」，不得承诺精确还原。

---

### 2.11 用途 → 不可丢要素（意图锚的表）

> 品牌宣传海报做着做着变成「好看的抽象图」，通常是用途带来的硬要素在迭代中被风格词替换掉了。本表把用途直接翻译成必须保留的要素，供 `intent.essentials` 补齐与每轮漂移检查；它是**必留清单**，不是追问清单，不必逐项问用户。

| 投放用途 | 不可丢要素（`source: purpose`） | 常见漂移 |
|---------|-------------------------------|---------|
| 品牌形象宣传 | 品牌标识 / 品牌主色 / 主推产品 / 品牌主张标题；主体仍是产品或品牌符号 | 变成纯艺术画面、产品消失、品牌色被流行配色替换 |
| **杂志封面** | 刊名 / 短钩子主标题（6–14 字）/ 一句副标题 / 期号，≤3 层；钩子须能在内页兑现；弱或无 CTA | 正文卖点堆上封面、把结论说尽让人无需翻开、标题党式虚假承诺；话术与排版详见 `copywriting-guide.md` §4 |
| **宣传单 / DM** | 主标题 + 2–4 条可验证卖点 + 证明 + 强 CTA + 联系方式 / 二维码；近距细读排版 | 全是形容词无利益点、CTA 消失、二维码被装饰遮挡；话术详见 `copywriting-guide.md` §4 |
| 展会侧墙 / 易拉宝 | 远距离可读的大标题、单一产品主体、品牌色、极少信息层级（≤3 层） | 塞进二维码与正文、多焦点争抢、近距细节挤掉远距可读性 |
| 社媒种草 / 信息流 | 可辨的产品实物、一句卖点、CTA、竖版文字安全边距 | 变成纯氛围图、产品只剩剪影、无行动号召 |
| 活动 / 促销 | 活动主题、时间地点、CTA、主视觉；构件按 §2.9 核对 | 时间地点被装饰覆盖、CTA 消失 |
| 新品发布 | 产品全貌或关键特写、产品名、发布信息；产品形状可辨 | 产品被风格化到认不出、规格信息丢失 |
| 企业招聘 / 文化 | 品牌标识、主张文案、真实人物状态（风格意图门见 §3.7） | 变成通用素材图、人脸失真 |

- 命中用途后，把该行要素逐项写入 `intent.essentials`，标记 `source: purpose`，并在中文明细中可见；用户原话已有的同类要素以 `source: user` 为准，不重复登记。
- **每轮强制对照**：候选批次、每次迭代新稿、正向定稿前，逐项检查这些要素是否仍在且可辨；被弱化或替换即修正草稿，不进入下一状态。
- 用户显式说「不要 XX」时，用户排除项优先于本表派生要素，登记到 `slots.exclusions` 并在 `design.md` 注明「用途表要素 XX 被用户显式覆盖」。
- 用户明确更换投放用途才算意图变更：更新 `intent.verbatim`、按新行重算 `essentials`，并在 `design.md` 留旧→新记录；仅改版式/配色不算变更用途。

---

## 3. 海报专属反向崩点

生成反向词时，除通用四来源外，优先检查下列海报专属崩点；仍须遵守「只能取反正向已有元素」与「不得排除用户明确要的元素」：

| 类别 | 反向项 |
|------|--------|
| 文字 | `illegible text`, `misspelled words`, `garbled letters`, `random characters`, `overlapping letters` |
| 无文字需求时 | `text`, `letters`, `typography`, `watermark text` |
| 产品 | `distorted product shape`, `wrong product color`, `extra product units`, `deformed logo` |
| 版式 | `cluttered layout`, `overlapping elements`, `no clear focal point`, `uneven spacing`, `cropped headline` |
| 色彩 | `muddy colors`, `low contrast`, `oversaturated neon` |
| 层级 | `competing focal points`, `unreadable hierarchy` |

- 用户明确要文字时，文字类反向项只取「 illegible / misspelled / garbled 」这类质量缺陷，不得直接排除 `text`。
- 用户明确不要文字时，文字类反向项才整组进入。
- **水印留白与海报底部信息（§3.21，仅生成分支且工具实际带水印时）**：底部 1/4 按画面高度留纯白时，标题 / CTA / logo 一律先上移到上方 3/4 重排、**不删字**；用户明确要底部文案则给 A 保留留白 / B 保留原构图接受水印，带水印工具默认 A。成图阶段可补 `reflection in bottom area, textured bottom band, objects in bottom quarter` 类反向项，但这类阶段项**不进 Prompt 交付的常规反向段**，也不把 `watermark` 当可消除对象写进专用反向项。详见 `watermark-safe-zone.md`。

---

## 4. 输出明细字段

命中海报域时，中文参数明细字段枚举替换为：

**最终效果 / 锚点·<name>（每个用户点名锚点各一行，按 §2.1.1 写具体属性；人物含国别/地域（§3.23）/穿搭/发型发色/身材三轴（胖瘦/体型/比例）/状态神情/年龄档与皮肤质感；多锚点时多行） / 锚点关系（主次+位置+互动） / 主视觉与产品呈现 / 标题文案 / 品牌上下文（有文案时必填，按 §3.17 写品牌名/调性/主打方向/业务/受众/目的，用户已给则复用） / 文案来源（用户提供逐字 / Agent 代写已授权并确认，二选一） / 文案策略（有文案时必填，按 §3.17 写载体+目标行为+话术策略+真实尺度检查；用户提供文案只写来源与载体不评价好坏） / 信息层级 / 版式构图 / 字体气质 / 色彩 / 画幅与投放用途 / 光影 / 镜头角度 / 情绪 / 背景 / 人景呼应（主视觉与环境同框时必填，按 §3.14） / 视觉参数组合（点名参数或效果词时必填，按 §3.15） / 排除项 / 人物反光处理（画面含人物时必填，按 §3.8.1 写皮肤衣物哑光与反向人像反光崩点） / 皮肤质感（画面含人物时必填，按 §3.8.2 写年龄档+正向皮肤词+反向老化崩点+痣/斑/青筋预算） / 美貌细节（用户提外貌/痣/脸型/模特脸/有特色时必填，按 §3.16 写脸型+痣四要素（标用户点名逐字或 Agent 判定+一句依据；不点痣也写依据）+辨识度维度+气质依据，不替用户定脸型） / 身材比例与体型（画面含人物时必填，按 §3.18 写 A 胖瘦档+B 体型档+C 头身比与腰线档+依据+解剖兼容说明；长腿档不排 `elongated limbs`） / 人物国别与地域特征（画面含人物时必填，按 §3.23 写国别/地域档+来源+可判据落点+风格与国籍分离说明；明示不限定写 `unspecified` 与风险提示） / 饰品搭配（画面含人物时必填，按 §3.19：不戴（显式排除）或品类+数量+佩戴位置+款式+材质+光泽+与衣服/身份/性格/人物特征四轴搭配依据；饰品高光只落本体、人物皮肤衣物仍哑光；多图身份常量一致） / 穿搭与造型联动（画面含人物时必填，按 §3.25 与 `clothing-guide.md` §10：场景 + 衣服风格/款式/颜色/材质/领口袖型/图案细节逐条原样落盘 + 妆容/发型/饰品联动依据；多场景逐场景一行、四视图增「四视图一致性」行） / 人物呈现合理性（画面含人物时必填，按 §3.12）**

通用绘图字段中的「构图」细化为「版式构图」，并新增前六项；不得留空写成「有设计感」。「最终效果」须写用户亲口说出的成效（给谁看 / 看完做什么或感受到什么），并经 `CONFIRM` 复述认可，不得用风格名或 Agent 反推代替。

- 命中设计流派时，在「字体气质」后加一行「设计流派」，写明流派名 + 从 §2.8 取用的版式/字体/色彩特征。
- 「主视觉与产品呈现」一行须写明动作/呈现状态（动态动作过程或静态悬浮角度+朝向+光线扫过），不得只写「产品居中」。
- 在明细末尾加「意图锚」一行，列 `intent.essentials` 各项及其来源（`user` / `purpose`），并注明本轮漂移检查结果；用途表派生项不得漏列。
- 印刷投放时，在明细末尾加「制作参数」一行，列 DPI / 出血 / 安全边距 / 色彩模式；屏幕投放只列分辨率与比例。

---

## 5. 与通用规则的关系

- 镜头/角度、光影、情绪的通用规则继续适用，镜头/角度仍必填。
- 用户明确说「不要文字 / 纯画面」时，标题文案槽位记为显式排除项，直接进入反向词，不再追问文字内容。
- 用户说「跟上次海报一样但换 XX」时，仍须走继承确认：给 1–2 个候选让用户点名，不得自动沿用上一版的风格与实物图。
- 流派、信息构件、制作参数、§2.11 用途→不可丢要素四张表都是**按需取用**，不是逐项追问清单；只问缺失且影响成稿的槽位，已填的不重复问。
- 意图锚、动作锚与效果锚对海报全域生效：§2.11 提供必留要素，§3.10 提供主体段的动作/呈现状态判据，效果锚来自用户亲口描述的最终成效；三者进 VERIFY 第 13、14、17 闸门。
- 锚点展开锚（§2.1.1 / §3.13）对海报全域生效：用户点名的人物/产品等主体必须逐个问清、逐行落盘，不被合并槽位吞掉；进 VERIFY 第 21 闸门。§2.11 用途表补的是 `source: purpose` 必留要素，**不是追问清单，不替代锚点展开**。
