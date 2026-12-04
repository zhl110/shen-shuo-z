# 人物身材比例与体型分类（判据库）

> 用途：写人时把「身材」从四个胖瘦词扩成三根独立轴，避免只写「匀称」就生成贴近现实普通人的五五分身材。
> 定位：**候选素材与判据库，不是「什么是美」的默认裁决**。档位无优劣，「女神级 / 更好看 / 身材夸张」属用户审美取向，由用户点名或候选选中，Agent 不替他判美丑。
> 硬边界：本文件管「身材怎么排布」；皮肤质感见 §3.8.2，脸型 / 痣见 §3.16（`beauty-details.md`），解剖防崩见 §3.12 ①，三者叠加、互不替代。

---

## 1. 三根独立轴（关键：只填一根就会生成普通人）

用户实测反馈：选了「身材匀称」→ 出来的人非常贴近现实生活、五五分、不好看。根因是旧规则把「身材体型」做成一个四选一槽位（瘦削 / 匀称 / 结实 / 丰腴），**只定了胖瘦量级，没定体型分布和身材比例**。

| 轴 | 定的是什么 | 取值 | 不填的后果 |
|----|-----------|------|-----------|
| **A 胖瘦量级** | 身体整体丰瘦、肌肉量 | 瘦削 / 匀称 / 结实 / 丰腴 | 身体体量失控 |
| **B 体型分布** | 肩、腰、臀、胸、腿的相对关系 | S 型 / 漏斗 / 梨 / 苹果 / 矩形 / 倒三角 | 曲线消失，变成通用直筒 |
| **C 身材比例** | 头身比、腿身比（视觉腰线）、躯干与四肢长度 | 写实 / 时尚 / 超模 / 风格化 | 五五分、腿短、显矮 |

**规则**：写人时 A、B、C 三轴都要定。用户只说了 A（如「匀称」），必须追问 B 和 C；用户说「女神级 / 大长腿 / 身材夸张」属 C 的取向，也要落到具体档位再写。三轴并入人物锚点同一槽位一次结构化追问，不按子项追加次数、不突破 12 问上限。

### 1.1 A 胖瘦量级：可见锚与「丰腴 ≠ 肥胖」边界（实测补丁）

> 实测缺陷：用户选「丰腴」，生成结果变胖——腰腹隆起、四肢臃肿、面部轮廓松垮。根因是 A 档只给一个标签词，`curvy fuller figure` / `plump` / `plus-size` 一类词会直接触发模型的「肥胖」画法。**量级必须写成可见细节，且必须划清与肥胖的边界。**

| 档 | 正向可见锚（必写，不能只给标签词） | 不能变成 | 该档反向崩点（只取正向已写档位的反面） |
|----|----------------------------------|---------|--------------------------------------|
| 瘦削 | `slender frame, visible collarbones, slim wrists and ankles, subtle muscle definition, flat midsection without hollow look` | 病态皮包骨 | `gaunt, emaciated, protruding ribs, hollow cheeks` |
| 匀称 | `balanced natural build, soft muscle tone on arms and legs, no visible excess volume, even shoulder-to-hip mass` | 普通五五分（那是 C 轴，不靠 A 解决） | `bulky, bloated, overly muscular` |
| 结实 | `toned athletic build, defined shoulders and arms, firm muscle mass without bulk, subtle abdominal definition` | 健美运动员块头 | `bodybuilder bulk, exaggerated muscles, swollen limbs` |
| **丰腴** | `full bust and hips, soft rounded contours, waist still visibly defined, smooth flat-looking midsection, slender wrists and ankles, soft upper arms, clear facial contour, no belly roll` | **肥胖 / 臃肿 / 双下巴** | `obese, bloated belly, love handles, double chin, swollen ankles, sagging facial contour, cellulite` |

**丰腴档五条硬判据（写人时逐条落地）**：

1. **量感只落胸臀，不落腰腹**：`full bust and hips` + `waist still visibly defined` + `smooth flat-looking midsection` 三句必须同现，缺一句判 A 档未写全。
2. **四肢仍纤细**：`slender wrists and ankles` + `soft upper arms` 必写，防模型把「丰腴」解读成全身发胖、腿粗短。
3. **面部轮廓清晰、无双下巴**：`clear facial contour`，反向排 `double chin, sagging facial contour`。
4. **禁翻成肥胖触发词**：正向**禁写** `chubby, plump, overweight, fat, plus-size, curvy and heavy`——这些词会让模型跳到肥胖画法；用户原话出现这些词时先澄清要的是「丰腴曲线」还是「偏胖体量」（见 §7）。
5. **与 B/C 轴叠加不替代**：丰腴是**量级**，梨 / 沙漏是**分布**，三七是**比例**。选了丰腴仍要选 B 和 C；丰腴 + 长腿档时腿的纤细锚更要写全（见 §2.2）。

**用户明确要「胖 / 微胖 / 大码」时**：那不是丰腴档，是用户主动选择——正向按用户原话写 `soft fuller build with rounded midsection`，**不套丰腴档的「腰腹平整」锚**，反向**不排** `obese, bloated belly, love handles`（那是用户要的效果），只排畸形崩点；明细注明「用户明确接受偏胖体量，非丰腴档」。不静默把「胖」改成「丰腴」，也不静默把「丰腴」画成「胖」。

---

## 2. 轴 C：身材比例档（头身比 × 视觉腰线）

### 2.1 头身比

| 档位 | 头身比 | 观感与用途 | 风险 |
|------|--------|-----------|------|
| 写实自然 | 7–7.5 头身 | 贴近现实普通人；纪实、普通人像 | 用户抱怨的「不好看 / 五五分」多来自这档，选它要确认用户真要纪实感 |
| 时尚好看 | 8 头身 | 修长、明显优于普通人、仍可信；**女神级起点**，海报 / 时尚人像安全档 | 无明显风险 |
| 超模 | 9 头身 | 强烈模特感、腿极长；时装 / 海报 | 写实场景慎用，易偏离生活感 |
| 风格化 | ≥9.5 头身 | 非现实比例；插画 / 动漫 / 时尚插画 | **写实禁用**；与 §3.12 ① 解剖口径冲突 |

### 2.2 腿身比（用可见锚点，不用抽象数字，更不能只写腰线）

> 实测缺陷：正向写了 `high waistline` 仍出五五分/腿短。根因是**只提高裤腰不等于提高胯部起点**——模型把腰线往上挪，躯干和胯部照旧，腿还是短。**腿身比必须写三锚：腰线高度 + 胯部起点 + 腿部可见分段。**

**判据**：以画面中可见的腰线、胯部（大腿根）、膝位与脚踝判断腿长，不是解剖测量值。模型读不懂「腿占身高 70%」这类数字，必须转成可见锚点。

#### 2.2.1 腿身比三锚（长腿档三句必须同现，缺一句判未写全）

| 锚 | 作用 | 正向英文锚 |
|----|------|-----------|
| ① **腰线高度** | 定视觉分界 | `high waistline well above mid-height`（三七）/ `slightly raised waistline`（四六）/ `natural waist at mid-height`（五五） |
| ② **胯部起点** | 定腿真正从哪开始，防「只提裤腰」 | `hip joint set high on the torso, compact torso above the hips, legs starting high at the hip` |
| ③ **腿部可见分段** | 防长腿但腿粗短 / 膝位过低 | `slender thighs, knee at natural height, slim ankles, smooth leg line` |

**三锚组合模板（按档直接取）**：

| 档位 | 观感 | 正向完整锚（三锚 + 关节自洽） |
|------|------|------------------------------|
| 五五分 | 腿与躯干等长，显矮显笨（写实） | `natural waist at mid-height, even torso-to-leg balance, hip joint at mid-height, natural joint placement` |
| 四六分 | 自然好看、不夸张 | `slightly raised waistline, hip joint slightly above mid-height, legs slightly longer than torso, slim ankles, natural joint placement` |
| 三七分 | 大长腿、超模感、女神级 | `high waistline well above mid-height, hip joint set high on the torso, compact torso above the hips, long legs starting high at the hip, slender thighs, knee at natural height, slim ankles, natural joint placement, anatomically coherent limbs` |
| 极端夸张 | 腰线接近胸下 | `very high waistline near the ribcage, extremely high hip joint, extremely long legs`；**写实禁用**，且仍写 `natural joint placement` |

#### 2.2.2 失败模式表（实测症状 → 根因 → 修正）

| 症状 | 根因 | 修正写法 |
|------|------|---------|
| 写了 `high waistline` 出来还是五五分 | 只有腰线锚，缺胯部起点 | 补锚② `hip joint set high on the torso, compact torso above the hips` |
| 腰线提高但腿仍粗短 | 缺腿部可见分段 | 补锚③ `slender thighs, knee at natural height, slim ankles` |
| 三七分被上衣 / 长外套盖没 | 腰线被遮挡，模型读不到 | 补可见线索：`high-waisted bottoms with belt visible, tucked-in top, hem above the hip joint`；衣服按 §3.25 全量落盘，**不删衣服，改写法让腰线可见** |
| 半身 / 中近景看不出腿身比 | 裁切到腰部以上，比例无从判断 | 写明 `standard 50mm natural perspective, no elongated upper torso`；需要验腿身比时另出全身视图，不靠半身图硬判 |
| 丰腴档腿被画粗短 | 「丰腴」被解读成整体发胖 | 丰腴锚的 `slender wrists and ankles` + 长腿锚③同现（§1.1） |
| 反向排了 `elongated limbs` 后腿又变短 | 反向词把用户要的长腿一起删掉 | 见 §4：长腿档禁排 `elongated limbs`，改排畸形崩点 |

#### 2.2.3 长腿档反向崩点（只取正向已写档位的反面）

`waistline at mid-height, low crotch seam, long torso with short legs, stubby legs, thick short thighs, knee set too low, legs merging into torso, shortened legs`

再加全档通用 `disjointed joints, uneven leg length, warped limbs, broken anatomy`。**禁排** `elongated limbs, long legs`（与用户选中档位冲突，见 §4/§5）。

**编译口径**：用户说「腿长 / 不要五五分 / 女神比例」→ 从 2.1 + 2.2 给具象候选让用户选（`8 头身 + 三七分大长腿` 是最常见的「好看但可信」档），不自行拍板；用户点名档位就原样落盘。正向三锚写全，中文明细写档位名 + 三锚 + 依据。

---

## 3. 轴 B：体型分布分类

> 民间叫法有重叠（比如 S 型与沙漏型常混用、漏斗与梨边界模糊）。**按视觉特征判据，不咬名称**；用户说名称时先确认他指的是哪种特征。

| 体型 | 肩 / 腰 / 臀 / 腿特征 | 气质 | 正向英文锚 | 风险与边界 |
|------|---------------------|------|-----------|-----------|
| **S 型 / 沙漏型** | 肩≈臀、腰明显细、胸臀丰满 | 曲线强、经典女性化 | `hourglass figure, balanced shoulders and hips, defined narrow waist, full bust and hips` | 腰不能细到束腰畸形；与 §3.12 ① 解剖口径同时成立 |
| **漏斗型** | 肩或胸较丰满 → 腰明显收 → 臀腿丰满，呈宽-窄-宽 | 比沙漏更强调下半身量感，落差大 | `inverted hourglass silhouette, full bust tapering to narrow waist, fuller hips and thighs` | 与梨型区别：漏斗上下都丰、腰极细；梨是肩窄、脂肪集中下半身 |
| **梨型 / A 型** | 肩窄、腰臀过渡平缓、臀腿丰满、上半身纤细 | 柔和、下半身重心 | `pear-shaped figure, narrow shoulders, fuller hips and thighs, slimmer upper body` | **必须同时写长腿档**，否则模型把腿画粗短，正好踩用户雷区 |
| **苹果型 / O 型** | 腰腹圆润、四肢相对纤细、肩臀接近 | 成熟、柔和 | `apple-shaped figure, rounded midsection, slimmer limbs` | 与「大长腿」可共存，写清四肢纤细 |
| **矩形 / H 型** | 肩腰臀接近、腰线不明显 | 利落、中性、运动感 | `straight athletic build, minimal waist definition, balanced shoulder and hip width` | 用户抱怨的「普通直筒」多来自这档，选它要确认用户真要中性运动感 |
| **倒三角 / V 型** | 肩明显宽于臀、腰细 | 力量感、气场 | `inverted triangle build, broad shoulders, narrow waist, narrower hips` | 与「柔美曲线」取向互斥，冲突时给 A/B 不静默改 |

**无优劣排序**。用户没定体型时问或给候选批次；`beauty-details.md` 的脸型和本表的体型同属观感项，都不由 Agent 裁决。

---

## 4. 与 §3.12 ① 的边界：美学长腿 ≠ 解剖畸形（必读）

§3.12 ① 曾把 `elongated limbs` 列为无条件反向必排，现按本节修正为**有条件**：这条词排的是**解剖失真**——手臂 / 腿被拉到关节错位、长度不符合人体结构。用户要的「腿长、八头身、三七分」是**美学比例档**，骨骼关节仍自洽，两者不是一回事。

| 情形 | 判定 | 反向写法 |
|------|------|---------|
| 用户选时尚 / 超模 / 三七分档，腿长但关节正常 | **合法**，按用户选择落盘 | **禁排 `elongated limbs`**——排了会把用户要的长腿一起删掉 |
| 关节错位、膝盖位置错、两腿长度不一、肢体弯折不合解剖 | 缺陷，任何档都排 | 排 `disjointed joints, unnatural knee placement, uneven leg length, warped limbs, broken anatomy` |
| 用户没定比例档，模型自行把腿拉长 | 观感项被脑补 | 回 `CLARIFY` 选档，不默认长腿也不默认写实 |
| 用户要写实自然 / 五五分 | 合法（用户选择） | 禁排 `short legs, low waistline`——那是用户要的效果 |

**正向写法必须成对**：写比例档的同时写一句解剖自洽锚，如 `8-head-tall fashion proportions, high waistline, long elegant legs, natural joint placement, anatomically coherent limbs`。只写「大长腿」不写关节锚，是缺陷。

---

## 5. 反向词生成（只取正向已写档位的可崩反面）

| 正向已写 | 反向可排 | 反向禁排 |
|---------|---------|---------|
| 时尚 / 超模 / 三七分长腿（含胯部起点锚） | `short legs, low waistline, low crotch seam, long torso with short legs, thick heavy torso, stubby legs, thick short thighs, knee set too low, legs merging into torso, shortened legs` | `elongated limbs, long legs`（与用户选择冲突） |
| 写实 / 五五分 | `stretched legs, unnatural long torso ratio, fashion-illustration proportions` | `short legs, even torso-to-leg balance`（与用户选择冲突） |
| **丰腴**（A 档） | `obese, bloated belly, love handles, double chin, swollen ankles, sagging facial contour, cellulite, belly roll` | `slender figure, thin body, flat chest`（与用户选择冲突）；正向禁写 `chubby, plump, overweight, fat, plus-size`（肥胖触发词，非丰腴锚） |
| 用户明确要胖 / 大码（非丰腴档） | 只排畸形崩点 | `obese, bloated belly, love handles`（用户主动要的效果，不排） |
| S 型 / 沙漏 | `straight boxy figure, no waist definition, flat hips` | `hourglass figure` |
| 梨型 | `narrow hips, fuller upper body, boyish straight figure` | `pear-shaped figure`；且不排 `fuller thighs`（那是用户选择） |
| 漏斗 / 倒三角 / 苹果 / 矩形 | 按已写特征取可崩反面 | 不写用户没选的其他体型词 |
| 所有档位通用 | `disjointed joints, uneven leg length, warped limbs, extra limbs, broken anatomy` | 与用户点名档位冲突的任何词 |

遵守 §6 反向红线：只取**正反向已出现元素**，不凭空添加正向没有的具体外观词。

---

## 6. 多图 / 四视图一致性

用户做角色四视图（正面 / 侧面 / 背面 / 四分之三）时，**头身比、腿身比（腰线高度 + 胯部起点 + 腿部可见分段）、体型分布、A 档量级与丰腴可见锚属身份常量**，四个视图必须一致——不能正面三七分、侧面五五分，或正面 S 型、背面矩形，也不能正面丰腴有腰、背面腰腹隆起。差异只允许落在姿态、动作、表情、光线与观察角度带来的可见面（§3.11 组图差异锚）；比例 / 体型 / 量级漂移判缺陷。被衣服遮挡的锚写「该视角被遮挡」，不得据此改档。

---

## 7. 追问与急救话术

- 用户只说「美女 / 女神级 / 身材好」：一次结构化清单给三轴候选——胖瘦量级（瘦削 / 匀称 / 结实 / 丰腴）+ 体型（S / 漏斗 / 梨 / 苹果 / 矩形 / 倒三角）+ 比例（写实 7 头身 / 时尚 8 头身 + 四六 / 超模 9 头身 + 三七）。**不自行选「女神身材」**，用户点名或候选选中才落盘。
- 用户说「不要五五分 / 腿长一点 / 腿身比不对」：确认 C 轴档位，提示「8 头身 + 三七分是好看但可信档，9 头身 + 三七分更接近超模」，给候选批次（固定 10 个，不足按实数），不默认拉腿。**定了档还要落三锚**：腰线高度 + `hip joint set high on the torso, compact torso above the hips` + `slender thighs, knee at natural height, slim ankles`，缺一不可；只写腰线必崩。
- 用户反馈「写了大长腿还是五五分」：按 §2.2.2 失败模式表逐条查——只写腰线补锚②，腿粗短补锚③，腰线被衣服盖住则补 `high-waisted bottoms with belt visible, tucked-in top`（不删衣服），半身图无法判腿身比则另出全身视图。
- 用户说「丰腴 / 丰满 / 肉感 / 微胖」：先确认是 A 轴量级还是 B 轴体型，再按 §1.1 给对照——「丰腴＝胸臀有量、腰仍可辨、四肢纤细、腹部平整、脸轮廓清晰」vs「肥胖＝腰腹隆起、四肢臃肿、双下巴」，问用户要哪种，不要直接翻 `plump / chubby`。用户坚持要胖则改按「用户明确要偏胖」分支落盘，不套丰腴反向。
- 用户说「身材夸张」：先问夸张的是量级（胖瘦）、曲线（体型）还是比例（腿长 / 头身），三者处理方式不同；不明确就走候选。
- 用户选梨型 + 大长腿：正向同时写 `narrow shoulders, fuller hips and thighs` 与 `high waistline, hip joint set high on the torso, slender thighs, slim ankles, natural joint placement`，防模型把腿画粗短。
- 用户选丰腴 + 大长腿：`full bust and hips, waist still visibly defined, smooth flat-looking midsection, slender wrists and ankles` 与腿身比三锚同现，防模型把丰腴画成整体胖、腿粗短。
- 用户说「真实一点 / 普通人」：确认是否真选写实 7 头身 + 五五分，并注明这一档与「女神级好看」取向相反，不静默替他升级比例。

---

## 8. 明细行格式

中文明细增一行「身材比例与体型」，写明：A 档（胖瘦量级 + 可见锚；丰腴须写「腰仍可辨 / 四肢纤细 / 腹部平整 / 脸轮廓清晰」四锚）+ B 档（体型分布 + 视觉特征）+ C 档（头身比 + 腿身比三锚：腰线高度 / 胯部起点 / 腿部可见分段）+ 依据（用户点名 / 候选选中）+ 与 §3.12 解剖口径的兼容说明。例：

```
身材比例与体型: 匀称量级（balanced natural build, soft muscle tone）+ S 型沙漏（肩臀平衡、腰明显细）+ 时尚 8 头身 / 三七分（用户选「女神级、不要五五分」）；腿身比三锚 high waistline well above mid-height / hip joint set high on the torso, compact torso above the hips / slender thighs, knee at natural height, slim ankles；关节位置自然、解剖自洽；反向排 short legs / low waistline / low crotch seam / long torso with short legs，不排 elongated limbs（用户明确要长腿）
```

丰腴档示例：

```
身材比例与体型: 丰腴量级（full bust and hips, waist still visibly defined, smooth flat-looking midsection, slender wrists and ankles, clear facial contour；用户点名「丰腴不要胖」）+ S 型沙漏 + 时尚 8 头身 / 四六分；反向排 obese / bloated belly / double chin，正向未写 chubby / plump / plus-size；解剖自洽
```
