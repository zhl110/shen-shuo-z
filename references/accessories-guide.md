# 人物饰品与配饰判据库（§3.19）

> 全品类饰品候选素材 + 搭配判据 + 反光边界 + 反向崩点。Rule 见 `prompt-quality-rules.md` §3.19，闸门见第 28 条。
>
> **定位：候选素材与判据库，不是默认审美裁决。** 戴不戴、戴哪几件、什么款式材质，全是观感项——用户没点名就问或给具象候选批次，Agent 不替用户挑、不因「美女就该戴项链」自动加饰品。下表每一项都是**可选素材**，不暗示哪件更好。

---

## 1. 触发与硬约束

- **触发**：绘图 / 海报 / 视频 / 文案四域只要涉及人物描写（含手持饰品的产品图）即生效；纯产品图、无人场景标不适用。
- **含人物必问一次**：在人物锚点槽内问「要不要饰品？不戴 / 戴（品类+款式+材质+光泽）」。用户明示「不戴任何首饰 / 干干净净」→ 登记显式排除项（`slots.accessories.value = none`），细节不再追问，反向排 `jewelry, accessories, rings, necklaces`。**用户没答、答「随便 / 你定」、喊停或 12 问到顶仍未定 → 按「不戴」落盘并标 `assumption: 饰品未确认，按不戴处理`**；不许反过来默认戴，那等于替用户加观感元素。
- **选戴才展开**：用户选戴后，在**同一人物锚点槽内一次结构化追问**列出当前缺失项（戴哪几类 / 款式 / 材质 / 光泽 / 搭配核对），不按子项追加 12 问；答不出的子项才单独走候选批次。
- **候选批次**：品类、款式、材质、光泽全是可枚举观感项，走 `question-playbooks.md` §1.2——先过意图、身份、场景筛出可用池，**固定抽满 10 个、随机不排序、各附一句定位说明、末尾固定「换一批」**；只有筛完可用池客观不足 10 个才给实数，禁给 2–9 个。本文件 §2–§4 每类都备足 ≥10 项以支撑批次。
- **数量预算**：默认全身 **≤3 类饰品**（避免堆砌成圣诞树）；用户明确要叠戴 / 满配按原话落盘，只提示风险、不静默删。同一类的多件（如三枚戒指）算该类 1 项，但要写清数量与佩戴位置。
- **动作联动**：饰品要跟着动作锚（§3.10）与人物呈现合理性（§3.12）走——手部特写时手上戒指必须出现且位置正确；佩戴物不得与姿态穿模（耳环穿过头发、项链陷进衣领、手镯悬空）；动作会让饰品晃动 / 反光扫过时按用户要求写，不自行加戏。

---

## 2. 全品类清单（八类，每类 ≥10 项）

> 下表「英文锚」是专业词提示，不是必须原样照抄；按平台语法与用户语言编译。用户点名的具体项优先于表内词。

| 类别 | 可选品类（每项均为独立候选） | 英文锚 |
|------|---------------------------|--------|
| **头饰** | 发夹 / 发卡 / 发箍 / 发带 / 发簪 / 发冠 / 皇冠 / 头巾 / 头纱 / 贝雷帽 / 渔夫帽 / 礼帽 / 棒球帽 / 猫耳发饰 | `hair clip`, `barrette`, `headband`, `hair ribbon`, `hairpin`, `hair crown`, `tiara`, `headscarf`, `veil`, `beret`, `bucket hat`, `fedora`, `cap`, `cat-ear hair accessory` |
| **耳饰** | 耳钉 / 圆耳环 / 垂坠耳环 / 耳夹 / 耳骨夹 / 耳扩 / 流苏耳坠 / 珍珠耳夹 / 几何耳钉 / 链条耳环 / 环形耳扣 | `stud earrings`, `hoop earrings`, `dangle earrings`, `clip-on earrings`, `ear cuffs`, `ear gauges`, `tassel earrings`, `pearl ear clips`, `geometric studs`, `chain earrings`, `huggie hoops` |
| **颈饰** | 细链项链 / 锁骨链 / 颈链 choker / 吊坠项链 / 多层叠戴 / 项圈 / 丝巾 / 领结 / 领带 / 领针 / 链条颈饰 / 宝石吊坠 | `delicate chain necklace`, `collarbone chain`, `choker`, `pendant necklace`, `layered necklaces`, `torc collar`, `silk neckerchief`, `bow tie`, `necktie`, `collar pin`, `chain necklace`, `gemstone pendant` |
| **手饰** | 素圈戒指 / 宝石戒指 / 对戒 / 尾戒 / 手镯 / 细手链 / 链条手链 / 串珠手链 / 手表 / 袖扣 / 手环 / 铆钉手带 | `plain band ring`, `gemstone ring`, `wedding band`, `pinky ring`, `bangle`, `fine bracelet`, `chain bracelet`, `beaded bracelet`, `wristwatch`, `cufflinks`, `arm cuff`, `studded wristband` |
| **腰饰** | 细腰带 / 宽腰带 / 链条腰带 / 腰封 / 腰链 / 腰包 / 金属扣带 / 编织腰带 / 皮绳腰带 / 吊坠腰链 | `thin belt`, `wide belt`, `chain belt`, `corset belt`, `waist chain`, `belt bag`, `metal buckle belt`, `woven belt`, `leather cord belt`, `draped waist chain` |
| **脚饰** | 脚链 / 踝链 / 趾环 / 鞋扣 / 鞋带饰 / 脚踝丝带 / 金属鞋饰 / 珠串脚链 / 绑带 / 袜饰 | `anklet`, `ankle chain`, `toe ring`, `shoe buckle`, `shoelace charm`, `ankle ribbon`, `metal shoe ornament`, `beaded anklet`, `leg wraps`, `decorative socks` |
| **身体饰品** | 胸针 / 徽章 / 吊牌 / 鼻环 / 眉钉 / 唇环 / 脐环 / 肩章 / 勋章 / 腰牌 | `brooch`, `badge`, `dog tag`, `nose ring`, `eyebrow piercing`, `lip ring`, `navel piercing`, `epaulette`, `medal`, `waist pendant` |
| **眼镜 / 面部** | 黑框眼镜 / 金属细框 / 墨镜 / 飞行员镜 / 猫眼镜 / 圆框镜 / 护目镜 / 单片眼镜 / 变色镜 / 无框眼镜 | `black frame glasses`, `thin metal frames`, `sunglasses`, `aviators`, `cat-eye glasses`, `round glasses`, `goggles`, `monocle`, `photochromic lenses`, `rimless glasses` |

- **筛池**：按人物身份、场景、年龄档、用户显式排除项过滤。儿童不进耳扩 / 唇环 / 脐环等成人穿孔类；正装商务不进鼻环 / 铆钉手带，除非用户点名反差；运动场景不进易脱落的长垂坠类。过滤只决定进不进池，**不决定排序**。
- **用户点名表外饰品**（如「玉佩」「佛珠」「家徽胸针」）：原样落盘，标 `source: user`；本表不覆盖、不替换成近义词。

---

## 3. 样式 / 材质 / 光泽候选池

### 3.1 样式（造型语言，≥10 项）

| 样式 | 英文锚 | 定位说明（候选批次用） |
|------|--------|---------------------|
| 极简细线 | `minimalist fine-line jewelry` | 存在感低，适合通勤与清冷气质 |
| 复古雕花 | `vintage filigree jewelry` | 有年代工艺感，适合复古 / 宫廷 |
| 几何硬朗 | `geometric angular jewelry` | 线条利落，适合都市与中性风 |
| 巴洛克繁复 | `ornate baroque jewelry` | 体量大、层次多，适合华丽舞台 |
| 东方古典 | `oriental classical ornament` | 玉石 / 簪钗语汇，适合国风 |
| 街头潮流 | `streetwear accessories` | 机能 / 涂鸦 / 叠戴，适合潮牌 |
| Y2K | `Y2K chunky jewelry` | 亮色塑料与金属混搭，千禧感 |
| 哥特暗黑 | `gothic dark metal jewelry` | 黑金属 / 尖角 / 皮质，暗黑气质 |
| 波西米亚 | `bohemian layered jewelry` | 串珠 / 流苏 / 叠戴，度假自由感 |
| 工业机能 | `industrial utilitarian hardware` | 卡扣 / 织带 / 哑黑金属，工装感 |
| 宫廷华丽 | `royal court jewelry` | 王冠 / 宝石密集，仪式感强 |
| 自然有机 | `organic nature-inspired jewelry` | 叶脉 / 贝壳 / 木质，柔和自然 |

### 3.2 材质（≥10 项）

| 材质 | 英文锚 | 光泽默认（可被用户覆盖） |
|------|--------|----------------------|
| 黄金 | `polished gold` | 镜面暖金属高光 |
| 玫瑰金 | `rose gold` | 柔和暖粉金属光 |
| 白金 / 铂金 | `platinum, white gold` | 冷白镜面高光 |
| 银 | `sterling silver` | 冷白高光，易氧化做旧 |
| 钛钢 | `titanium steel` | 硬朗哑灰金属光 |
| 珍珠 | `cultured pearl` | 柔和晕彩，非镜面 |
| 玉石 / 翡翠 | `jade stone` | 温润半通透，非镜面 |
| 钻石 | `faceted diamond` | 强闪烁火彩 |
| 彩色宝石 | `colored gemstone` | 通透折射 + 火彩 |
| 水晶 | `crystal` | 通透折射 |
| 玛瑙 / 琥珀 | `agate, amber` | 温润半通透 |
| 皮革 / 织绳 | `leather, braided cord` | 哑光，无镜面 |
| 珐琅 | `enamel finish` | 釉面柔光 |
| 树脂 / 木质 / 陶瓷 | `resin, wood, ceramic` | 哑光至半哑光 |

- 材质决定光泽基准，但**光泽仍需单独问**（用户可选「黄金但做拉丝哑光」）；材质与光泽冲突（如「木质镜面抛光」）只提示并给 A/B，默认维持用户要求，不静默改。

### 3.3 光泽（≥10 项，与 §3.8.1 分区严格对接）

| 光泽 | 英文锚 | 落点许可 |
|------|--------|---------|
| 镜面抛光 | `high-polish mirror finish` | 仅饰品本体 |
| 拉丝哑光 | `brushed matte metal` | 饰品本体，整体哑光风格首选 |
| 喷砂磨砂 | `sandblasted matte finish` | 饰品本体 |
| 镶钻闪烁 | `diamond sparkle, faceted glint` | 仅宝石 / 镶嵌面 |
| 珍珠晕彩 | `soft pearl iridescence` | 仅珍珠本体 |
| 氧化做旧 | `oxidized antique finish` | 饰品本体 |
| 珐琅釉面 | `glossy enamel glaze` | 仅珐琅面 |
| 蚀刻纹理 | `etched texture, engraved surface` | 饰品本体 |
| 雾面磨砂 | `frosted matte surface` | 饰品本体 |
| 宝石通透折射 | `gemstone refraction, caustics` | 仅宝石本体 |
| 哑光织物 | `matte textile finish` | 丝巾 / 织带 / 皮绳 |

**反光红线**：以上光泽**只允许落在饰品本体**，不得写到人物皮肤与衣物——皮肤与衣物仍按 §3.8.1 强制哑光零镜面（`matte skin, matte fabric`）。正向要把饰品光泽与人物哑光**分成两句写**，例如：`high-polish silver bangle catching the window light; matte skin and matte fabric, no specular sheen on face or clothing`。反向排饰品崩点时**不得**把 `glossy fabric, dewy skin` 等人像反光词误伤进来；同理，饰品需要金属高光时也不得因人物哑光规则把饰品高光删掉（那是 §3.8.1 允许的「道具 / 产品」光泽）。

**整体哑光冲突**：用户要「整体哑光 / 不要任何亮闪闪」却又选了钻石或镜面黄金 → 提示「饰品光泽与整体哑光冲突」，给 A 保留饰品高光作为唯一亮点 / B 饰品改拉丝磨砂，**默认走用户先说的那个**，不自行替换材质或删饰品。

---

## 4. 搭配判据（用户点名的核心需求）

> 四轴都要过，输出时中文明细「饰品搭配」行逐轴写依据。判据是**检查工具**，不是替用户做审美裁决：发现违和先提示并给 A/B，默认维持用户要求；只有用户确认改才改正向。

| 轴 | 判据（连读检查） | 相容例 | 违和例 / 修正 |
|----|----------------|-------|--------------|
| **① 与衣服** | 「穿搭句 + 饰品句」连读：领口决定颈部饰品、色系呼应或刻意对比、材质轻重相当、风格一致 | V 领针织 + 细链垂坠；高领 + 胸针 / 耳饰；皮革夹克 + 银色链条；丝质长裙 + 珍珠 | 高领毛衣 + 贴颈 choker（被衣领吃掉）→ 改胸针或耳饰；正式西装 + 塑料 Y2K 大链 → 提示反差并给 A/B；全身哑光棉麻 + 密集水钻 → 提示重心冲突 |
| **② 与人物类型 / 身份** | 「身份句 + 饰品句」连读：年龄、职业、场合是否成立 | 职场女性 + 细表 / 小耳钉；舞台歌手 + 巴洛克大件；国风模特 + 玉簪 | 儿童 + 成人穿孔类 → 踢出候选池；教师面试 + 鼻环铆钉 → 提示身份违和，用户点名叛逆人设才保留；工地 / 运动场景 + 垂坠宝石项链 → 改贴身运动款 |
| **③ 与性格气质** | 「气质句 + 饰品句」连读：张扬 / 内敛、清冷 / 温暖是否与造型语言同向 | 内敛清冷 + 细银链 / 几何耳钉；张扬华丽 + 叠戴金饰 / 大宝石 | 温柔知性 + 哥特尖角铆钉 → 提示反差，用户点名「外柔内酷」则按原话落盘并注明；活泼少女 + 沉重王冠 → 提示重心违和 |
| **④ 与人物特征** | 「脸型 / 发型 / 肤色 / 身材句 + 饰品句」连读：修饰关系成立、不被遮挡、体量匹配 | 圆脸 + 纵向垂坠耳环；盘发 + 造型耳饰；低马尾 + 发簪；娇小体型 + 小件细链 | 长脸 + 超长垂坠（进一步拉长）→ 提示；大耳环 + 厚刘海遮挡 → 改发夹或露耳发型；娇小 + 巨型肩饰 → 提示体量失衡。肤色冷暖配金属色只作**候选说明**，不得由 Agent 替用户判定肤色冷暖 |

- **数量与焦点**：饰品不得抢主体第一焦点；海报 / 人像构图里饰品属于第二层细节，除非用户点名「首饰就是主角」。全身 ≤3 类（§1），且至少一类落在视线路径上（耳 / 颈 / 手），否则写了也看不见。
- **穿着动作一致性**：戒指 / 手链要与手部姿态同框；低头 / 回眸时耳饰才可见；戴帽时头饰不叠戴冲突。动作与饰品打架时按 §3.12 修正正向，不靠后期圆场。
- **冲突处理统一口径**：连读违和 → 列出「哪两句连读不通」，给 A 按判据改 / B 保留用户原意（注明为刻意反差），**默认维持用户要求**；不选就停在 `CLARIFY` 请用户定，不静默删饰品、不静默换款。

---

## 5. 多图 / 四视图身份常量

- 饰品品类、款式、材质、光泽、数量、佩戴位置属**身份常量**，正面 / 侧面 / 背面 / 四分之三视图逐图一致；差异只允许落在姿态、动作、表情、光线（§3.11 / §3.18）。
- 因视角遮挡而某张看不见饰品（如背面看不到项链）不算漂移，但**不得擅自摘掉或换款**；明细注明「背面视角项链被头发遮挡」。
- 「图 1 戴金镯图 2 变银镯」「图 3 戒指消失」「四视图耳环左右不一致」判身份崩坏，回 `COMPOSE` 修正后才交付。

---

## 6. 反向词表（只对正向已写饰品取崩点）

> 遵守 §6.4「崩点优先 / 只取反正向已出现元素」：正向写了金镯才排金镯的崩点，**正向没写项链就不写 `necklace` 进反向**。通用项只作补充。

| 崩点类型 | 反向词 | 适用条件 |
|---------|-------|---------|
| 形状熔化 / 变形 | `melting jewelry, distorted accessories, warped chain links, deformed ring` | 正向写了具体饰品造型 |
| 数量漂移 | `extra rings, missing earring, duplicated necklace, uneven pair of earrings` | 正向写了成对 / 多件饰品 |
| 位置漂移 / 穿模 | `floating jewelry, jewelry embedded in skin, earring passing through hair, necklace sinking into clothing` | 正向写了佩戴位置或特定姿态 |
| 材质失真 | `plastic-looking metal, flat unlit gemstone, fake pearl texture` | 正向写了金属 / 宝石 / 珍珠材质 |
| 光泽失效（饰品） | `dull tarnished silver, flat unlit metal, no gemstone sparkle` | 正向明确写了该饰品的高光 / 火彩 |
| 不戴时的排除 | `jewelry, accessories, rings, necklaces, earrings, bracelets` | 仅用户明示「不戴任何饰品」时才用 |
| 通用补充 | `low quality accessories, blurry ornament details` | 仅补充，不顶替上面针对性崩点 |

**红线**：反向**禁止**出现 `glossy fabric, dewy skin, wet shiny skin, oily skin` 等人像反光词（那是皮肤 / 衣物，不归饰品管，且会误伤 §3.8.1 的分区）；也禁止排用户明确要的饰品品类（6.4 一致性红线）。

---

## 7. 追问与急救话术

| 用户说 | 追问 / 处理 |
|-------|-----------|
| 「画个戴首饰的美女」 | 按 §1 在人物锚点槽问：「戴哪几类？发饰 / 耳饰 / 颈饰 / 手饰 / 腰饰 / 眼镜，可多选；每类给你 10 个具体款挑，不戴也行。」不自行定款式 |
| 「好看就行 / 你配」 | 观感项不脑补：先给「戴 / 不戴」二元确认；戴则按品类→样式→材质→光泽逐项给固定 10 个候选批次；用户坚持「你决定」仍须报出选择请他确认，不直接落盘 |
| 「首饰别太夸张」 | 落「极简细线 / 细链小件 / 哑光贵金属」方向，走候选批次由用户选中；不把「不夸张」直接翻译成某一种材质 |
| 「要跟衣服搭」 | 按 §4 ① 连读检查：先确认穿搭已定，再问「同色系呼应还是金属色对比？饰品体量跟衣服轻重相当吗？」；违和给 A/B，默认维持用户要求 |
| 「高级感首饰」 | 「高级」是模糊词：拆成材质 + 样式 + 光泽三项可判据维度（如白金 / 极简几何 / 拉丝哑光）走候选批次，不写 `luxury jewelry` 空词 |
| 「戴满了 / 叠戴」 | 按 §1 数量预算提示「超过 3 类会抢主体焦点」，给 A 保留满配 / B 减到 3 类，默认走 A；用户选定后逐类问清，不合并成一句「很多首饰」 |
| 「不戴首饰」 | 写 `slots.accessories.value = none` 并登记显式排除项，反向按 §6 不戴行写；后续迭代未点名不重新加回 |
| 「多图首饰不一样」 | 提示身份常量与 §5：多图 / 四视图同一个人饰品应一致，差异只放姿态动作表情光线；用户坚持换款则按原话落盘并注明，不判身份崩坏 |

---

## 8. 明细格式

中文明细增「饰品搭配」一行，写：

```
饰品搭配: <不戴（显式排除）｜品类+数量+佩戴位置>；<款式>；<材质>；<光泽>（仅饰品本体）；
          搭配核对：<与衣服 / 身份 / 性格 / 特征 四轴各一句依据>；
          反光分区：<饰品光泽写法> + 人物皮肤衣物哑光（§3.8.1）；
          多图：<身份常量一致｜某视角遮挡说明>
```

海报域该行写在「锚点·<人物名>」之后、「人物反光处理」之前；VERIFY 第 28 条逐轴检查。
