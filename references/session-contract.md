# 会话契约 — 状态、文件、写回时机

> `session.json` 是会话唯一真相。对话内容与文件不一致时，以 `session.json` 为准重新对齐 `prompt.txt`。
> 正向 Prompt 与反向提示词是同一轮的成对产物，必须同版写回。

---

## 1. 目录与命名

```
[工作目录]/.shen-shuo/
├── sessions/
│   └── YYYY-MM-DD_关键词/
│       ├── session.json
│       ├── prompt.txt
│       ├── design.md
│       ├── reference-images/
│       └── output/
│           └── variations/
├── profiles/
└── README.md
```

- 会话名：`YYYY-MM-DD_2-6字主题`。例：`2026-11-30_暖光猫娘`。
- 主题从用户原话提取；用户没给主题时用领域名（drawing/video/web/copy）。
- 若工作目录不可写，明确询问用户换目录；不要静默写到别处。

---

## 2. `session.json` Schema

```json
{
  "session_id": "2026-11-30_暖光猫娘",
  "domain": "drawing",
  "delivery_form": "image",
  "web_slots": null,  // web/both 时填；技术栈字段 tech_stack_mode / tech_stack_layers[] / stack_integration 见字段表
  "mode": "guided",
  "platform": "midjourney",
  "image_count": 4,
  "look_count": null,  // 多场景造型数；含糊时只问一句「几套？」（数字不走候选），未命中填 null
  "view_set": null,    // 四视图 / 三视图角度清单；命中时一次一项问后写入，未命中填 null
  "look_variants": [], // 多场景时每套一条 {scene, clothing, makeup, hair, accessories, basis}；身份常量跨套一致，见 §3.25
  "status": "NEGATIVE",
  "intent": {
    "verbatim": "品牌宣传海报，主推我们的扬声器，用于展会侧墙",
    "essentials": [
      {"value": "品牌宣传（非纯艺术画面）", "source": "user"},
      {"value": "扬声器产品", "source": "user"},
      {"value": "展会侧墙投放", "source": "user"}
    ],
    "desired_effect": "让展会现场走过的人远远就能认出是我们的扬声器，觉得这个品牌专业、值得停下来看；来源：用户确认",
    "anchors": [
      {"name": "年轻女性", "type": "person", "source": "user", "attributes": {"identity": "品牌模特", "nationality": "中国 / 东亚（候选选中）", "nationality_features": ["黑直发", "平直眉眼", "中式素雅穿搭语境"], "appearance": "25 岁、五官柔和", "hair": "深棕长直发", "body_type": "匀称（A 胖瘦量级）", "body_shape": "S 型沙漏：肩臀平衡、腰明显细（B 体型分布）", "body_proportion": "时尚 8 头身 + 三七分高腰线（C）：long legs starting high on the torso, natural joint placement", "clothing": "浅色西装套裙、哑光面料", "pose": "侧躺凝视镜头", "expression": "微笑", "state": "放松", "age_tier": "青年", "skin_texture": "smooth youthful skin, fine natural texture, even tone, matte；痣 1 颗、无斑、青筋不写", "face_shape": "鹅蛋脸、清晰下颌线", "mole_details": {"location": "外眼角下方", "size": "米粒大（约 2mm）", "color": "深褐", "count": 1, "effect": "泪痣、点睛", "source": "agent_decision", "basis": "用户要清冷有故事感，泪痣作记忆点且青年档 1 颗未超预算；用户未点名痣、未追问"}, "distinctiveness": ["单眼皮", "眼距略宽"], "accessories": "细银锁骨链 + 小珍珠耳钉 + 简约腕表（用户候选选中，3 类）"}},
      {"name": "扬声器", "type": "product", "source": "user", "attributes": {"category": "书架音箱", "shape": "长方体木质箱体", "color": "胡桃木色", "material": "木纹+金属网罩", "presentation": "场景中置于展台"}}
    ],
    "anchor_relation": "人物在后侧躺，产品在前展台上，人物视线落向产品；第一焦点为产品"
  },
  "slots": {
    "subject": {"value": "年轻女性，侧躺，凝视镜头", "source": "user", "confirmed": true},
    "nationality": {"value": "中国 / 东亚；黑直发 + 平直眉眼 + 中式素雅穿搭语境（用户确认）", "source": "candidate", "confirmed": true},
    "style": {"value": "写实摄影", "source": "user", "confirmed": true},
    "camera": {"value": "平视半身，85mm 中长焦，浅景深", "source": "user", "confirmed": true},
    "lighting": {"value": "45° 前侧柔光，1:2，3200K", "source": "user", "confirmed": true},
    "scene_relation": {"value": "暖米白穿搭呼应米白墙面；窗光落左脸颊（人物哑光）；杯在手边桌上；主体约占 1/2；背景减饱和不抢焦点", "source": "user", "confirmed": true},
    "skin_texture": {"value": "青年档：smooth youthful skin, fine natural texture, even tone, matte；痣 1 颗、无斑、青筋不写；反向排 bulging veins / age spots / rough skin texture", "source": "user", "confirmed": true},
    "beauty_details": {"value": "鹅蛋脸+清晰下颌线（候选选中）；外眼角下方米粒大深褐泪痣 1 颗、无其他痣（Agent 判定，依据：清冷故事感 + 青年档预算）；单眼皮+眼距略宽 → 清冷有记忆点、非通用网红脸", "source": "candidate", "mole_source": "agent_decision", "mole_basis": "用户未点名痣；按整体清冷故事感判定泪痣作记忆点，未超青年档 1–2 颗预算，未追问", "confirmed": true},
    "body_proportions": {"value": "A 匀称量级 + B S 型沙漏 + C 时尚 8 头身 / 三七分；腿身比三锚 high waistline well above mid-height / hip joint set high on the torso, compact torso above the hips / slender thighs, knee at natural height, slim ankles + natural joint placement；反向排 short legs / low waistline / low crotch seam / long torso with short legs，禁排 elongated limbs（用户要长腿）", "source": "candidate", "confirmed": true},
    "accessories": {"value": "细银锁骨链 + 小珍珠耳钉 + 简约腕表；high-polish silver / soft pearl iridescence（仅饰品本体）+ matte skin, matte fabric；四轴搭配已核对；多图身份常量一致", "source": "candidate", "confirmed": true},
    "clothing": {"value": "场景=咖啡厅写真；燕麦色 V 领针织 + 米色直筒西裤 + 乐福鞋（用户逐条点名，原样落盘）；C 微宽松 / D V 领长袖 MIDI / E 哑光针织与棉 / F 暖调低饱和 / G 细罗纹无印花 / H 前塞衣角、褶皱仅肘部与腰头", "source": "user", "details_all_preserved": true, "confirmed": true},
    "look_linkage": {"value": "衣服 + 妆容 + 发型 + 饰品四件套；衣服定后按 clothing-guide.md §4 咖啡厅写真行与 §5.1 极简通勤行筛池，§5.3 难看组合已踢出；候选第 3 组由用户选中才写回", "source": "candidate", "basis": "§4 场景行 + §5.1 风格→妆容表；未选中组不进正向/反向", "confirmed": true},
    "styling": {"value": "侧分短发 + 自然眉 + 无饰品（候选第 3 组）", "source": "candidate", "basis": "§3.1 方脸用侧分柔化下颌角、§3.2 方脸配自然眉显英气；难看组合已踢出池；用户未点名则推荐不落盘", "confirmed": true},
    "brand_context": {"value": "Ruiyin / 专业稳重 / 主打扬声器 / 外贸参展 / 采购商 / 让观众驻足", "source": "user", "confirmed": true},
    "copy_source": {"value": "user", "source": "user", "confirmed": true},
    "copy_strategy": {"value": "载体=展会侧墙；目标=远距认出品牌并驻足；话术=一句主张+单一产品远读；尺度=无绝对化与编造数字；未混用其他载体策略", "source": "user", "confirmed": true},
    "visual_params": {"value": "85mm + 平视 + 45° 柔光 1:2 + 3200K + f/2 浅景深；无互斥", "source": "user", "confirmed": true},
    "mood": {"value": "安静治愈（3200K 柔光 + 暖橙低饱和 + 留白）", "source": "user", "confirmed": true},
    "exclusions": {"value": ["文字", "水印"], "source": "user", "confirmed": true}
  },
  "generation": {
    "capability": {"chainable": true, "source": "observed", "note": "工具能把上一阶段图像作为下一阶段参考", "checked_at": "2026-12-01T16:40:00+08:00"},
    "stages": [
      {"image_index": 1, "stage": "color_block", "path": "output/stages/1_color.png", "locked": "主色/辅色/面积/构图位置", "passed": true, "checked_at": "2026-12-01T16:41:00+08:00"},
      {"image_index": 1, "stage": "clay_model", "path": "output/stages/1_clay.png", "locked": "轮廓/比例/姿态/机位", "passed": true, "checked_at": "2026-12-01T16:42:00+08:00"},
      {"image_index": 1, "stage": "line_art", "path": "output/stages/1_line.png", "locked": "五官/服饰/饰品/道具细节线", "passed": true, "checked_at": "2026-12-01T16:43:00+08:00"},
      {"image_index": 1, "stage": "final", "path": "output/1_final.png", "locked": "全要素且与前三阶段一致", "passed": true, "checked_at": "2026-12-01T16:44:00+08:00"}
    ],
    "degraded_stages": [],
    "watermark": {"has_watermark": true, "source": "user", "ratio_split": "top3:bottom1", "checked_at": "2026-12-01T16:40:00+08:00"},
    "note": "阶段提示词与中间图不交付，只交最终成图；未生成时本对象不存在"
  },
  "open_questions": ["光从哪里来？"],
  "compose_confirmation": {
    "restated": "我理解你想要的是：让展会走过的人远远认出我们的扬声器、觉得品牌专业值得驻足；关键要求是品牌+产品+侧墙投放，对吗？",
    "restated_ok": true,
    "asked": true,
    "missing_at_ask": [],
    "answer": "出吧",
    "answered_at": "2026-12-01T10:02:00+08:00"
  },
  "candidate_history": {
    "style": ["赛博朋克", "蒸汽朋克", "赛博霓虹光"],
    "版式构图": ["居中对称", "左对齐网格", "杂志式非对称"]
  },
  "conflicts": [],
  "assumptions": ["画幅默认 9:16（用户未指定）"],
  "negative_prompt": {
    "text": "--no blurry, watermark, text, extra fingers, deformed hands, cartoon",
    "platform_form": "suffix",
    "pasteable": true,
    "sources": ["user_explicit", "style_opposite", "attribute_inverse", "platform_defect"],
    "positive_rewrite": null,
    "consistent_with": 1,
    "generated_at": "2026-11-30T15:05:00+08:00"
  },
  "tools": {"checked_at": null, "available": [], "unavailable": []},
  "version": 1,
  "created_at": "2026-11-30T14:52:15+08:00",
  "updated_at": "2026-11-30T15:05:00+08:00"
}
```

字段约束：

| 字段 | 取值 | 说明 |
|------|------|------|
| `domain` | `drawing` / `video` / `web` / `copy` | 判不出时填 `unknown` 并追问一次 |
| `delivery_form` | `image` / `web` / `both` / null | 最终产物形态。用户明说产物按原话落盘；只给设计风格没说产物先留 null，`CLARIFY` 必问一次「出图片还是做网页，两者都要也行」后才定，不默认图片、不靠「网页封面图」字样猜；未定不得进入后续必填清单，喊停到顶未定列入 `compose_confirmation.missing_at_ask`；见 `prompt-quality-rules.md` §3.24 与 `web-prompt-guide.md` §1 |
| `web_slots` | 对象 / null | 仅 `delivery_form: web` / `both` 时填：页面类型 / 技术栈方案（前置、先判简繁；复杂页分层后逐层定）/ 视觉风格 / 区块清单 / 交互基调 / 响应式与产出规格各 `{value, source, confirmed}`，逐区块参数与组件按需展开；技术栈方案未定（复杂页含分层未定）不算网页形态问完；`both` 时与图片 slots 并存、设计风格原文作共享常量不改写；纯图片形态填 null |
| `web_slots.engine_selection_basis` | 对象 / null | 仅 `web` / `both` 填：效果最优首选技术 + 一句「为什么它最能达成该效果」+ `source`（`user` / `candidate` / `agent_recommended` / `user_override`）；按 `web-prompt-guide.md` §3.0 判据表产出、不以轻量 / 好部署 / 成本低 / 写法简单为由降档；复杂页逐层各写一份 basis；用户坚持效果更弱方案时记 `tradeoff` 一句效果代价（复杂页写明哪层不达标）；未定技术时填 null |
| `web_slots.tech_stack_mode` | `single` / `layered` / null | 仅 `web` / `both` 填：先按效果目标判简繁——简单页（单屏 / 纯文字 / 单一表单 / 只有一类主要效果）`single`；复杂页（多类效果同页共存）默认 `layered`，混合是复杂页最优形态而非兜底；未判填 null，不得进入区块拆解 |
| `web_slots.tech_stack_layers[]` | 数组 / 空 | 仅 `tech_stack_mode: layered` 填：每层一项 `{layer, effect, engine, basis, source, confirmed, interfaces}`，`layer` 取视觉渲染层 / 版式文字层 / 交互编排层 / 状态数据层或用户自定义，`interfaces` 写与相邻层的通信方式；分层与每层引擎均须用户确认（分层一次一项、逐层一次一层），未确认不写回；`single` 时为空数组 |
| `web_slots.stack_integration` | 对象 / null | 仅 `layered` 填：叠放层级（z-index / 前后 / 文字层是否独立 DOM）/ 层间通信（自定义事件 / Store / postMessage / CSS 变量）/ 加载顺序与降级 / 性能预算（主推动效 ≤3 类、层数粒子纹理上限）；全部层定完后统一问一次；`single` 时填 null |
| `mode` | `fast` / `guided` / `iterate` | 由入口策略判定 |
| `platform` | 平台标识或 `unknown` | 用户没说时先问，不默认编造 |
| `image_count` | 整数 / null | 用户本轮要一次出几张图；N≥2 时必须等于交付的张数并触发组图差异锚 §3.11，数量含糊时只问一句「要几张？」（数字不走候选批次）；N=1 或单图任务填 1 或 null |
| `status` | 状态机 11 个状态之一 | 每次状态迁移必须写回；含 `CONFIRM`、`NEGATIVE` |
| `compose_confirmation.asked` | true / false | 是否已逐字问出「现在基本信息我都已经掌握了，是否需要出最终的 Prompt？」 |
| `compose_confirmation.missing_at_ask` | 数组 | 询问时仍未问到的必填项；用户喊停/12 问到顶时必填，正常问完为空 |
| `compose_confirmation.answer` | 字符串 / null | 用户对确认句的回答；null 或含糊回答时禁止进入 `COMPOSE`，只有明确同意（是/出吧/可以出/就按这个出）才放行 |
| `compose_confirmation.answered_at` | ISO 时间 / null | 用户回答时间；迭代预授权「改完直接出」也要写入 |
| `source_prompt` | 字符串 / null | 仅外部导入迭代使用：用户贴入的现成 Prompt 逐字保存，不润色、不重排；原文自带的反向词逐字存入 `negative_prompt.source_from_user` 作为重算起点；未点名槽位从此处原样保留 |
| `intent.verbatim` | 字符串，用户原始意图的逐字记录 | 在 `CAPTURE` 由用户原话写入，不润色、不缩写；迭代默认冻结，只有用户明确改变目的才更新，并在 `design.md` 留「原意图→新意图」记录 |
| `intent.essentials` | 数组，每项 `{value, source}` | 不可丢失的要素；`source: user` 来自用户原话，`source: purpose` 来自海报「用途→不可丢要素」表；每轮 `COMPOSE`/`ITERATE` 后逐项对照，丢失或被弱化即判漂移并修正 |
| `intent.desired_effect` | 字符串 / null | 用户亲口说出的最终效果（给谁看 / 看完要做什么或感受到什么）；`CAPTURE` 时置 null，`CLARIFY` 第一问问出后写入；形容词或风格名不算答出；为 null 时禁止进入 `CONFIRM` 获准出稿 |
| `intent.anchors` | 数组 / null | 用户原话点名的具象锚点，逐字登记 `{name, type: person\|product\|animal\|symbol\|place, source: user, attributes}`；`CAPTURE` 时拆出全部锚点，≥2 个不得合并成单一「主视觉」；`CLARIFY` 逐个问清 `attributes`（人物：身份/外貌/着装/姿态/表情；产品：品类/外形/颜色/材质/呈现形态），用户没说的观感项必须问或经具象候选选中，不得脑补；无用户点名锚点时填 null 或空数组。见 `prompt-quality-rules.md` §3.13 |
| `intent.anchor_relation` | 字符串 / null | 多锚点的主次（谁是第一焦点）、相对位置、互动关系；`CLARIFY` 与锚点属性一并确定，决定海报信息层级；单锚点填 null |
| `compose_confirmation.restated` | 字符串 / null | 出稿前复述给用户的一句话理解（效果 + 关键要求）；用户认可后 `restated_ok: true`，纠正则回 `CLARIFY` 修正并重述 |
| `compose_confirmation.restated_ok` | true / false / null | 用户是否认可复述；非 true 时禁止进入 `COMPOSE` |
| `slots.*.source` | `user` / `inferred` / `default` / `archive` | `user` 值不可被补全覆盖；`archive` 表示经用户点名确认后从存档继承，须在中文明细标注来源 |
| `slots.*.spec_class`（可选） | `constant` / `increment` / `exclusion` | 仅分段产物使用：整篇成立→`constant`，只作用某段→`increment`，不希望出现→`exclusion`；单段产物不填 |
| `slots.camera` | 绘图必填；景别+视角+焦段+景深 | 用户没说时按主体与用途补全，登记 `assumptions`；「哪种角度产生什么效果」见 `visual-parameters.md` §3，效果词须走候选批次由用户选 |
| `slots.nationality` | 含人物时必填；国别 / 地域档或 `unspecified` + 用户确认的可判据落点 + 来源（`user` / `candidate`） | 用户没点名必须问一次、走 `nationality-guide.md` §2 固定 10 候选，不默认欧美 / 日韩或任何具体地域；「随便 / 你定」仍须用户选；喊停或 12 问到顶未定列入 `compose_confirmation.missing_at_ask`，只有用户明示不限定才写 `unspecified` 并标 `assumption`；风格词（日系 / 韩系 / 欧美风 / 国风）不等于国籍；写回 `intent.anchors[].attributes.nationality` / `nationality_features`，多图身份常量一致；见 `prompt-quality-rules.md` §3.23 |
| `slots.scene_relation` | 主体+环境同框时必填；色彩/质感/光线/道具呼应至少一项 + 人景主次占比 + 空间层次 | 观感项须用户确认或经具象候选选中，禁止「场景标配」脑补；人物外观（穿搭/发型发色/身材三轴/状态神情）写入 `intent.anchors[].attributes`，同一锚点槽内一次结构化追问，不按子项追加次数；见 `prompt-quality-rules.md` §3.14 |
| `slots.body_proportions` | 含人物时必填；A 胖瘦量级（含可见锚）+ B 体型分布（S 型/漏斗/梨/苹果/矩形/倒三角）+ C 头身比与腿身比三锚（腰线高度/胯部起点/腿部可见分段） | 三轴都须用户点名或经具象候选选中，Agent 不自行选美、不默认拉腿；只写「匀称」不算身材填完；**长腿档正向写全三锚 + 关节锚（`natural joint placement, anatomically coherent limbs`），反向禁排 `elongated limbs` 改排 `low crotch seam, long torso with short legs, disjointed joints`**；**丰腴档写全五锚（`full bust and hips, waist still visibly defined, smooth flat-looking midsection, slender wrists and ankles, clear facial contour`），正向禁 `chubby/plump/overweight/fat/plus-size`，反向排 `obese, bloated belly, love handles, double chin`；用户明确要胖则按原话落盘不套丰腴反向**；多图/四视图比例三锚、体型、量级作身份常量逐视图一致；写入 `intent.anchors[].attributes.body_type` / `body_shape` / `body_proportion`；见 `prompt-quality-rules.md` §3.18 与 `body-proportions.md` §1.1/§2.2 |
| `slots.styling` | 用户提帅哥 / 男生 / 造型 / 妆容 / 怎么配好看 / 你推荐时必填；写选中组合（发型 + 妆容 + 饰品建议）+ 一句适配依据 + 来源（`user` / `candidate`）；不涉及人物或用户明确不做外貌细化标不适用 | 观感项，Agent 只按 `styling-guide.md` §5 推荐候选（好看池筛出、§4 难看组合踢出池、随机抽 10 组附依据、正文编号 1–10 + 换一批），不替用户拍板、未选中组合不写进正向；男女妆容词库 §2.2 分列（含主流新发型 / 女妆 / 男妆项，新款须在 §3.1 / §3.2 续表有脸型适配行、§4 有踩雷行才算进池，无挂靠的死词不用）；不替代 §3.16 脸型必问、§3.19 饰品戴不戴必问；写回 `intent.anchors[].attributes.hair` / `makeup` / `accessories`；见 `styling-guide.md` 与 §3.22 |
| `slots.accessories` | 含人物时必填（可为 `none`）；不戴 = 显式排除，戴 = 品类（头/耳/颈/手/腰/脚/身体/眼镜）+ 数量 + 佩戴位置 + 款式 + 材质 + 光泽 + 四轴搭配依据 + 反光分区 + 多图说明 | 戴不戴属观感项，必在人物锚点槽问一次；用户没答/随便/喊停到顶按 `none` 落盘并标 `assumption`，**禁止默认戴**；选戴则品类/款式/材质/光泽经用户点名或候选批次选中（固定 10 个），并入同一锚点槽一次追问、不追加 12 问；四轴（衣服/身份/性格/人物特征）连读核对，违和给 A/B、默认维持用户要求；饰品高光只落本体、人物皮肤衣物仍哑光（§3.8.1）；默认 ≤3 类；多图身份常量一致；写回 `intent.anchors[].attributes.accessories`；见 `accessories-guide.md` 与 §3.19 |
| `look_count` / `view_set` / `look_variants[]` | 特殊组图槽：多场景造型数 / 四视图角度清单 / 逐套造型数组 | `look_count` 含糊时只问一句数字、说清直接落盘；`view_set` 按固定 10 候选一次一项问角度（用户给了直接落盘）；`look_variants[]` 每套写 `{scene, clothing, makeup, hair, accessories, basis}`，身份常量跨套一致。四视图时 `image_count` = 视图数、身份常量与整套造型逐图一致、背面细节只写背面；两者同时出现先按场景分组再组内做视图，`CONFIRM` 复述总张数。见 `clothing-guide.md` §7/§8 与 §3.25 |
| `slots.clothing` | 含人物时必填（用户明示不做穿搭细化才标不适用）；场景 + 衣服 A–H 八维逐条属性 + `details_all_preserved` | **用户点名的每件衣服与每处细节全部逐条原样写入 `value` 与正向 Prompt / 明细，禁概括删减或只挑风格+颜色**；A 风格 / B 套装构成逐件 / C 廓形版型 / D 领口袖型衣长 / E 面料 / F 颜色 / G 图案装饰 / H 穿着状态与受力褶皱；缺项逐项问、每轮一项、各走固定 10 候选，并入人物锚点槽只计 1 次 12 问；用户没答 / 喊停到顶未定列入 `compose_confirmation.missing_at_ask`，只有明示「衣服你定」才按 `assumption` 落盘；衣料哑光零镜面、褶皱限受力点 2–4 处；写回 `intent.anchors[].attributes.clothing`；见 `clothing-guide.md` §2 与 §3.25 |
| `slots.look_linkage` | 含人物时必填；写场景 + 选中的「衣服 + 妆容 + 发型 + 饰品」四件套 + 一句联动依据 + 来源（`user` / `candidate`） | 观感项，Agent 只按 `clothing-guide.md` §4 场景矩阵 / §5 风格→妆容表筛好看池、§5.3 难看组合踢池、随机抽满 10 组附依据、正文编号 1–10 + 换一批；**不替用户拍板，用户选中整套才写回**；未选中组不进正向或反向；用户只要某类时只给该类但仍按联动判据筛；不替代 §3.19 饰品戴不戴必问、§3.22 造型推荐；写回 `intent.anchors[].attributes` 与 `slots.clothing` / `slots.styling` / `slots.accessories` |
| `slots.skin_texture` | 含人物时必填；年龄档 + 正向皮肤词 + 反向老化崩点 + 痣/斑/青筋预算 | 年龄档属观感项，须用户确认或经具象候选选中，Agent 不自行判青年；青年档光滑细腻哑光、痣 1–2 颗、无斑、青筋极轻微或不写；「水嫩/光滑」仍是零镜面纹理诉求；写回人物锚点 `attributes.age_tier` / `attributes.skin_texture`；见 `prompt-quality-rules.md` §3.8.2 |
| `slots.beauty_details` | 用户提外貌 / 痣 / 脸型 / 模特脸 / 有特色时必填；脸型 + 痣四要素（含来源）+ 辨识度维度 + 气质依据 | **脸型 / 辨识度维度**属观感项，须用户点名或经具象候选选中，Agent 不替他定脸型、不生成通用网红脸；模特脸 / 高级脸拆成 ≥2 项可判据维度。**痣是唯一例外**：用户点名（含「不要痣」）则逐字照办、`mole_source: user`；未点名则由 Agent 按 `beauty-details.md` §1.1 判定点不点与四要素、`mole_source: agent_decision` 并写 `mole_basis` 一句依据，**不追问、不列为缺项、不标 assumption**；「有特色」不等于必须点痣；痣数守 §3.8.2 年龄档预算；写回人物锚点 `attributes.face_shape` / `attributes.mole_details` / `attributes.distinctiveness`；多图痣位锁定为身份常量；规则见 §3.16 |
| `slots.brand_context` | 画面 / 物料含文案时必填；品牌名 / 调性 / 主打方向 / 业务 / 目标受众 / 传播目的 | 用户已给过的直接复用、标 `source: user` 不重复问；品牌名/认证/数据属可核查事实，用户没给不写、不许编；六项并入标题文案槽一次结构化追问，不按子项追加次数；见 `copywriting-guide.md` §2 与 `prompt-quality-rules.md` §3.17 |
| `slots.copy_source` | 画面含文案时必填；`user`（用户提供逐字）/ `agent`（用户明确授权代写）二选一 | 用户没给文案也没授权不出稿；「写点吸引人的」不算授权；代写稿须品牌上下文齐 + 用户逐字确认才定稿；用户提供则原样采用不润色 |
| `slots.copy_strategy` | 画面含文案时必填；载体 + 目标行为 + 话术策略 + 真实尺度检查 | 先定载体再写文案，一个载体一个主诉求；杂志封面/宣传单/展会/社媒等策略表见 `copywriting-guide.md` §4；禁绝对化用语与编造数字、禁标题党虚假承诺；用户提供文案时只写来源与载体、不评价好坏 |
| `slots.visual_params` | 点名参数或效果词时必填；视角/焦段 + 光位/光比/色温 + 色彩档 + 景深/画幅 + 组合逻辑 | 参数→效果表见 `visual-parameters.md`；效果词走候选批次、不自行拍板；互斥表按该文件 §4 检查，冲突给 A/B、默认维持用户要求；见 `prompt-quality-rules.md` §3.15 |
| `slots.mood` | 触发式；情绪词 + 光/色/构图落点 | 用户提到情绪词时必须具体化，不得原样塞进 Prompt |
| `slots.exclusions` | 数组，显式排除项 | 用户「不要/别出现」原样登记，直接进反向词 |
| `slots.*.confirmed` | true / false | 只有用户确认或「直接出」才置 true |
| `candidate_history` | 对象，键为槽位名，值为已展示候选名数组 | 候选批次去重依据；每批**固定 10 个**（仅可用池客观不足才给实数）、随机不排序、末尾固定「换一批」；换一批前先把当前批次写入并去重累积，下一批必须排除这些项；池子耗尽或满 3 批转开放式追问；用户选中后停止向该槽位出候选 |
| `conflicts` | 数组 | 非空时禁止进入 DELIVER |
| `assumptions` | 数组 | 所有补全项必须登记，交付时可见；含反向词自动补全 |
| `negative_prompt.text` | 字符串 | 本轮反向提示词正文，与 `prompt.txt` 的反向段逐字一致 |
| `negative_prompt.platform_form` | `negative_field` / `suffix` / `unsupported` / `constraint_list` | 决定输出形态；`delivery_form: web` 时为 `constraint_list`（反向约束清单，非模型 Negative Prompt），与图片平台 Negative 词不混用 |
| `negative_prompt.pasteable` | true / false | 不可粘贴平台必须同时有 `positive_rewrite` |
| `negative_prompt.sources` | 数组 | 四类来源标记，便于追溯 |
| `negative_prompt.consistent_with` | 整数 | 对应的正向版本号；正向变更未重算视为未完成 |
| `generation` | 对象 / 不存在 | **仅 `GENERATE` 分支存在**；用户只要 Prompt 时不写。`capability` 记工具能否链式使用上一阶段图像（`chainable` / `source` / `note` / `checked_at`），不按工具名预设、不编造参数；`stages[]` 逐图逐阶段记 `image_index` / `stage`（`color_block` / `clay_model` / `line_art` / `final`）/ `path` / `locked` / `passed` / `checked_at`；`degraded_stages` 记跳过的环节；`watermark` 记 `has_watermark` / `source` / `ratio_split: top3:bottom1` / `checked_at`，无水印工具写 `false` 且不人为留白 |
| `generation.stages[].path`（中间图） | `output/stages/` 下路径 | 色块图 / 白膜图 / 线稿图只作内部质检，**不交付、不展示**；用户明确要看才单独给出；最终成图路径写 `output/` 与 `design.md` |

---

## 3. 写回时机（强制）

| 触发 | 立即动作 |
|------|---------|
| 新建会话 | 建目录 + 建三份空文件 + 写 `status: IDLE` |
| 检测到同目录历史会话 / 存档 | 只登记为「可沿用候选」，最多问一句；**不写 `slots`、不建续用态**；只有用户显式说沿用才载入对应 `session.json` 或存档 |
| `CAPTURE` 抽取用户原话 | **先写 `intent.verbatim`（逐字）、`intent.essentials`、`intent.desired_effect: null`、`intent.anchors`（逐字拆出全部用户点名锚点）**，再抽槽位、**写 `delivery_form`（用户明说产物按原话落 `image`/`web`/`both`，没说留 null）**；海报按用途表补 `source: purpose` 项 |
| `CLARIFY` 判定输出形态 | `delivery_form` 为 null 时先问一次「最后出图片，还是做能渲染的网页？两者都要也行」，写 `delivery_form` 与来源（用户明说 / CLARIFY 确认）；`web`/`both` 建 `web_slots` 并按 `web-prompt-guide.md` §2 逐项追问、技术栈方案前置：先判简繁、复杂页先定分层（一次一项）再逐层定引擎（一次一层）、全部层定完后统一问层间接口；`both` 保留用户设计风格原文作共享常量；未定则列入 `compose_confirmation.missing_at_ask`（§3.24） |
| `web` 形态技术栈 / 区块 / 动效定稿 | 写 `web_slots.tech_stack_mode` / `web_slots.tech_stack_layers[]` / `web_slots.stack_integration` / `web_slots.blocks` / `web_slots.interaction` / `web_slots.responsive_spec`（`source: user`/`candidate`/`agent_recommended`、`confirmed: true`）；先判简繁，复杂页写 `layered` 并逐层写 `{layer, effect, engine, basis, source, confirmed, interfaces}`（分层一次一项、逐层定引擎一次一层，全部层定完后统一写 `stack_integration`），简单页写 `single` 不写 layers；技术按 `web-prompt-guide.md` §3.0 效果目标→技术判据表给效果最优推荐 + 依据、再走 §3.1 固定 10 候选（当前批次写入 `candidate_history.技术栈方案`），依据写 `web_slots.engine_selection_basis`（复杂页逐层写；用户坚持弱方案记 `tradeoff`，复杂页写明哪层不达标）；用户明示「你定 / 哪个效果好就用哪个」才直接写回，其余须用户确认；区块一次展开一个；反向写 `negative_prompt.platform_form: constraint_list` 与 3–8 项禁用短句 |
| `CLARIFY` 第一问拿到效果 | 写 `intent.desired_effect`（用户亲口，不得是 Agent 反推）；形容词/风格名不算，继续追问到可感知成效 |
| 用户答完人物锚点 / 背景的结构化清单 | 写 `intent.anchors[].attributes`（`hair` / `body_type` / `body_shape` / `body_proportion` / `clothing` / `state` / `age_tier` / `skin_texture` 等）、`slots.skin_texture`（年龄档+皮肤词+预算）、`slots.body_proportions`（三轴档位+关节锚+反向边界）与 `slots.scene_relation`（呼应 / 占比 / 层次）；同一槽内一次追问不按子项计数，用户答不出的子项才单独走候选批次并写回 `candidate_history`；**痣不在该追问清单内**——用户点名则照办，未点名由 Agent 按 `beauty-details.md` §1.1 判定时写回 `mole_details`（`source: agent_decision` + `basis`） |
| 用户点名 / 候选选中人物国别与地域，或明示不限定 | 写 `slots.nationality.value`（国别 / 地域档或 `unspecified`）、`source: user` / `candidate`、`confirmed: true`，并写回 `intent.anchors[].attributes.nationality`；选中后只问一句确认可判据落点，确认后写 `attributes.nationality_features`（数组或字符串）；把当前批次候选名写入 `candidate_history.nationality`。用户喊停 / 12 问到顶仍未定则列入 `compose_confirmation.missing_at_ask`，只有明示不限定才写 `unspecified` 并标 `assumption`，正向与反向均不写族裔词；多图 / 四视图作身份常量逐图一致（§3.23） |
| 用户确认年龄档或经候选选中 | 写 `intent.anchors[].attributes.age_tier` 与 `slots.skin_texture`（`source: user` / `candidate`，`confirmed: true`）；用户喊停或 12 问到顶仍未定档才按青年默认并标 `assumption`；正向变更时重算皮肤反向崩点 |
| 用户确认脸型 / 辨识度或经候选选中（痣单独按来源写） | 写 `intent.anchors[].attributes.face_shape` / `distinctiveness` 与 `slots.beauty_details`，标 `source: user` / `candidate`、`confirmed: true`；脸型喊停到顶仍未定则在明细标 `assumption: 脸型未确认` 且正向不写具体脸型词。**痣分流**：用户点名（含「不要痣」）→ 写 `mole_details`（位置+大小+颜色+数量+effect，`source: user`，`confirmed: true`）逐字照办；用户未点名 → Agent 按 `beauty-details.md` §1.1 判定点不点与四要素，写 `mole_details`（`source: agent_decision` + `basis` 一句依据）与 `slots.beauty_details.mole_source` / `mole_basis`，**不追问、不标 assumption、不算缺项**；「有特色」不自动触发点痣 |
| 用户确认不戴饰品 / 选戴并定品类款式材质光泽 | 不戴则写 `slots.accessories.value = none` 并登记显式排除项、反向写饰品排除词；选戴则写 `slots.accessories`（各子项 `source: user` / `candidate`、`confirmed: true`）与 `intent.anchors[].attributes.accessories`，标四轴搭配依据 + 饰品光泽只落本体 + 多图身份常量；用户没答/随便/喊停到顶仍未定才按 `none` 落盘并标 `assumption: 饰品未确认`，不得默认戴；正向变更时重算饰品反向崩点，不得把人像反光词写成饰品崩点 |
| 用户选中造型推荐组合 / 点名妆容发型 | 写 `slots.styling`（`value` = 选中组合、`source: user` / `candidate`、`basis` = 对应 `styling-guide.md` §3.x 的依据一句、`confirmed: true`）与 `intent.anchors[].attributes.hair` / `makeup`；把当前批次 10 组名写入 `candidate_history.styling`；**用户未选中前任何推荐组合都不落盘、不进正向/反向**；点名难看组合则给 A/B 提示、默认 A 并在 `basis` 注明「用户坚持，风险已提示」（§3.22） |
| 用户点名衣服细节 / 候选选中衣服或整套造型 | 写 `slots.clothing`（`value` 逐条写用户点名的每件衣服与每处细节，`details_all_preserved: true`，`source: user` / `candidate`，`confirmed: true`）与 `intent.anchors[].attributes.clothing`；写 `slots.look_linkage`（四件套组合 + 一句 `clothing-guide.md` §4/§5 依据 + 来源）并同步 `slots.styling` / `slots.accessories`；当前批次候选写入 `candidate_history.clothing` / `candidate_history.look_linkage`；**用户未选中前候选不落盘、不进正向/反向，用户点名的细节不得因推荐而替换或删减**；四视图写 `view_set`、多场景写 `look_count` 与 `look_variants[]`，`CONFIRM` 复述总张数 |
| 用户给文案逐字内容 / 明确授权代写 | 用户提供则写 `slots.copy_source = user` 并把文案逐字记入 `slots.copy_text`（`source: user`，不润色）；用户授权代写则写 `slots.copy_source = agent`，先写 `slots.brand_context` 六项（`source: user` / `candidate`）、确定了载体就写 `slots.copy_strategy`（载体 + 目标 + 话术 + 尺度）；代写文案在 `CONFIRM` 逐字获认可后才写 `slots.copy_text`（`source: agent, confirmed: true`）；品牌事实用户没给不写、不许编 |
| 用户贴入现成 Prompt 要求改 / 升级 / 优化 | 原文逐字写 `source_prompt`（含原文反向词则存 `negative_prompt.source_from_user`）→ 从原文抽槽位标 `source: user` → 复述确认基线；**未点名槽位冻结，不追问、不补齐** |
| 每轮迭代新稿 / 用户答完一个问题 | 用 `intent.essentials` 与 `intent.anchors` 逐项对照候选稿：有锚点或要素丢失、被替换、被弱化、只留其一 → 先修正再写回；漂移不得带入下一状态 |
| 用户明确改变核心目的 | 更新 `intent.verbatim` 并重算 `essentials`（旧项保留在 `design.md` 变更记录）；未经明确确认，任何「换风格/加元素」都不改写意图锚 |
| 用户确认任一参数 | 更新对应 slot → 写 `prompt.txt` / `design.md` / `session.json` |
| 用户说「出 3 张 / 来 4 张 / 一组」或生成阶段指定张数 | 写 `image_count`；含糊时先问一句「要几张？」再写。N≥2 时各图姿态/动作/表情按 `prompt-quality-rules.md` §3.11 逐张推导，差异场景依据写进 `design.md`，不把同一条 Prompt 复用 N 次 |
| 必填槽位全部问完 / 用户喊停 / 12 问到顶 | 核对必填清单与效果锚 → 先复述理解「我理解你想要的是 XX，对吗？」→ 用户认可写 `compose_confirmation.restated`、`restated_ok: true`（纠正则回 CLARIFY）→ 有缺项先列出 → 逐字问「现在基本信息我都已经掌握了，是否需要出最终的 Prompt？」→ 写 `compose_confirmation.asked`、`missing_at_ask`，置 `status: CONFIRM` |
| 用户在 `CONFIRM` 明确同意出稿 | 写 `compose_confirmation.answer` 与 `answered_at` → 且 `restated_ok` 为 true 才允许进入 `COMPOSE`；复述被纠正、未答/答非所问/要求补问则回 `CLARIFY` 或保持等待，**不得写正向 Prompt** |
| 向用户给出一批候选 | 把这批候选名写入 `candidate_history[槽位名]`（去重）→ 写回 session.json |
| 用户说「换一批 / 都不行 / 再来几组」 | 读 `candidate_history` → 排除已展示项重建可用池 → **固定抽满 10 个（仅池子客观不足才给实数）** → 新批次写回 history；池子耗尽或满 3 批转开放式追问 |
| 用户点名某个候选 | 写 `slots.<槽位>.value` 并置 `confirmed: true` → `design.md` 记「第 N 批选定」→ 写回；停止向该槽位出候选 |
| 用户说「不要 XX / 去掉 XX」 | 登记到 `slots.exclusions` → 写回 → 后续反向词必须包含该项 |
| 用户说「改成 XX / 换 XX / 加个 XX」 | 只改目标 slot → 写回 → `design.md` 追加一行变更记录 |
| 用户明确要求生成，进入 `GENERATE` | 先写 `generation.capability`（按当前工具实际能否链式用上一阶段图像判定）；水印状态确定则写 `generation.watermark`（带则上 3 下 1，不带则 `has_watermark: false`）；不确定才各问一句（不计入 12 问），没答按「不支持 / 不带」处理；**不写进 `prompt.txt`，不改已定稿正反向 Prompt** |
| 分阶段每一步通过 | 写 `generation.stages[]`（图序 / 阶段 / 路径 / 锁定项 / 是否通过 / 时间）；漂移则重做该阶段并更新记录；跳过环节写 `generation.degraded_stages`；中间图存 `output/stages/` 不展示 |
| 成图生成并通过一致性检查 | 写 `generation.stages[]` 的 `final` 项与成图路径到 `design.md` / `output/`；**只把成图交付用户**，中间三图不作为交付物 |
| **正向 Prompt 定稿（确认/停止词/迭代新稿）** | **自动生成反向词 → 写 `negative_prompt` → 追加到 `prompt.txt` → `design.md` 记来源 → `status: NEGATIVE`** |
| 状态迁移（CAPTURE→CLARIFY→NEGATIVE→…） | 更新 `status` 与 `updated_at` 后写回 |
| 冲突产生或消除 | 更新 `conflicts` 后写回 |
| 用户要求存档 | 写 `profiles/<name>.json`，并回到 IDLE |
| 写入失败 | 明确告知「未保存成功」，继续内存态，不假装已写 |

---

## 4. 文件职责

| 文件 | 写什么 | 不写什么 |
|------|--------|---------|
| `prompt.txt` | 当前最新 Prompt：正向正文（平台格式）+ 反向段；不可粘贴平台附正向等价改写 | 中文讲解、教程、菜单 |
| `design.md` | 参数明细、排除项来源、反向词生成依据、补全假设、变更记录、参考图来源 | 成品代码 |
| `session.json` | 机器可读状态，含 `negative_prompt` 与版本对应 | 长篇自然语言 |
| `profiles/*.json` | 跨会话偏好：`favorite` / `tags` / `taste_notes` / `pitfalls` / `implementation_notes` / `exclusion_preferences` | 完整会话日志 |

---

## 5. 恢复与迭代

> **默认新建（fresh-by-default）**：同一个文件夹里存在历史会话，只说明「这里做过」，**不是本次续用的授权**。每次启动默认新建会话目录（`YYYY-MM-DD_关键词`），从用户本轮原话从头抽槽位；历史 `session.json` 与 `profiles/` 的槽位值在用户显式点名前都不进入本次 `slots`。

- **显式沿用才算沿用**：用户说「用上一次 / 沿用上次 / 接着上次来 / 跟上次一样 / 改上次那个」才算点名；检测到历史会话最多问一句「检测到上次方案，要沿用吗？不说就从头来」——用户没提、答非所问、说「不用 / 重新来」或直接给新需求，一律新建。**把「问过」当成「默认沿用」视为违规。**
- **未生成图片的历史不算待续**：上次只交付了 Prompt、没有生成成品，是已完成的交付（Prompt 即终点），不是未完成任务；不得据此自动恢复，也不得主动问「要不要继续上次」。
- 新会话开始：先扫 `.shen-shuo/profiles/` 中同 `domain` 且 `favorite: true` 的档案；有匹配时最多给 1–2 个候选并问「要用哪个？还是新建？」——**用户未明确点名（含未回答）就新建，不把任何存档的风格、素材、实物图写入本轮 slots 或 Prompt**。
- **继承必须显式确认**：用户点名某个存档后，才把该存档的槽位值载入；载入项标记 `source: archive` 并在中文明细标注来源。风格与素材分开确认：用户只点名风格时，素材（实物图、产品图、参考图）仍须本轮重新指定或单独确认，不得顺带沿用。
- 用户说「跟上次一样但换 XX」：先给出匹配存档让用户确认是哪一个；确认后加载其 `negative_prompt`，只替换被点名槽位，其余原样保留；正向变化后重算反向词。
- 用户说「回退」：从 `output/variations/` 或 `design.md` 变更记录恢复上一版，正反向成对恢复并写回三份文件；这属于用户明确点名，视为已确认。
- 迭代只解冻目标槽位；其他槽位 `confirmed: true` 的保持冻结。
- 外部 Prompt 导入迭代：贴入的是别处生成的 Prompt（非本 Skill 存档）时，`source_prompt` 逐字落盘；复述确认基线后只解冻点名槽位，未点名处连措辞原样保留，不得当新需求重新编译、不得借「缺项照问」重写冻结项；原文反向词作重算起点，只重算改动项；详见 `SKILL.md` §3.2。
- 用户长期偏好（如「永远不要水印」）在 `ARCHIVE` 时写入 `profiles/*.json.exclusion_preferences`，后续会话默认带入反向词——偏好类排除项属长期约定，不受「未点名不继承」限制；风格与素材不受此豁免。

---

## 6. 完成标准（DELIVER 的出口条件）

1. `prompt.txt` 与对话中交付的正向 Prompt 及反向段逐字一致；`intent.essentials` 每一项均能在正向 Prompt 或中文明细中找到对应，无漂移；`intent.anchors` 每个锚点在明细中各占一行「锚点·<name>」且有具体属性，`anchor_relation` 已定。
2. `session.json` 中 `conflicts` 为空，`status` 为 `DELIVER` 或 `IDLE`。
3. `negative_prompt.consistent_with` 等于当前正向版本；反向词已按平台形态输出。
4. 所有 `assumptions` 与反向词来源在中文参数明细中可见。
5. `intent.desired_effect` 非空且来自用户；本域必填槽位已逐项问完（或用户喊停/到顶并已确认接受缺项）；`compose_confirmation.restated_ok` 为 true 且 `answer` 为明确同意；用户只要 Prompt 不要成品同样须过这两步。
6. N≥2 时 `image_count` 已落盘且等于交付张数；每张有独立正向 Prompt 与配对反向词，姿态/动作/表情未全张一致，差异场景依据已写入 `design.md`。
7. 若生成了成品，成品路径写入 `design.md`，版本快照放入 `output/variations/`。
8. 主体与环境同框时 `slots.scene_relation` 已确认且明细含「人景呼应」行；人物锚点 `attributes` 含穿搭 / 发型发色 / 身材三轴（胖瘦 / 体型 / 比例）/ 状态神情（或用户明示不需要的注明）。含人物时 `slots.nationality` 已确认、明细含「人物国别与地域特征」行：国别 / 地域经用户点名或固定 10 候选选中、未默认欧美 / 日韩或任何具体地域、风格词未被当国籍、可判据落点经用户确认、喊停或到顶未定已在 `CONFIRM` 列缺项且只有用户明示不限定才写 `unspecified` 并标 `assumption`、反向只取正向已写地域特征且未写用户点名国别的反面、多图身份常量一致（§3.23）；含人物时 `slots.skin_texture` 已确认、明细含「皮肤质感」行，年龄档经用户确认或候选选中（未定档走青年默认并标 `assumption`），正向皮肤词与反向老化崩点按档写全、痣/斑/青筋预算合规。含人物时 `slots.body_proportions` 已确认、明细含「身材比例与体型」行，A 胖瘦 / B 体型 / C 头身比与腿身比三轴均经用户点名或候选选中（只写「匀称」不算齐全）、未自行选美或默认拉腿；**长腿档正向含腿身比三锚（腰线高度 + 胯部起点 + 腿部可见分段）与关节锚、反向未排 `elongated limbs`**；**丰腴档含五锚且正向无肥胖触发词、反向排 `obese/bloated belly/double chin`；用户明确要胖则按原话落盘并注明**；多图 / 四视图比例三锚、体型、量级一致。用户提外貌 / 痣 / 脸型 / 模特脸 / 有特色时 `slots.beauty_details` 已确认、明细含「美貌细节」行：脸型与辨识度维度经用户点名或候选选中、模糊审美词已拆成 ≥2 项可判据维度、未生成通用网红脸；**痣用户点名则逐字照办且反向未误排、未点名则 `mole_source: agent_decision` 且 `mole_basis` 非空（含「不点」的依据）、未追问用户、未因「有特色」机械点痣**；痣数未超年龄档预算、多图身份特征一致。含人物时 `slots.accessories` 已确认且明细含「饰品搭配」行：已问戴不戴、未定按 `none` 并标 `assumption` 未默认戴，选戴则品类/款式/材质/光泽经用户点名或候选选中、与衣服/身份/性格/人物特征四轴连读无违和（或已注明刻意反差）、饰品高光只落本体而人物皮肤衣物仍哑光、反向未引正向没写的饰品或人像反光词、默认未超 3 类、多图饰品身份常量一致（§3.19 与 `accessories-guide.md`）。含人物时 `slots.clothing` 与 `slots.look_linkage` 已确认且明细含「穿搭与造型联动」行：用户点名的每件衣服与每处细节全部逐条写进 `slots.clothing.value` 与正向 Prompt / 明细（`details_all_preserved: true`，未被概括删减或只挑风格+颜色），A–H 八维缺项已逐项问或经具象候选选中（每轮一项、固定 10 候选、未用 4 项工具承载），场景已定，衣服与妆容 / 发型 / 饰品按 `clothing-guide.md` §4/§5 成套联动且 §5.3 难看组合已踢出池、四件套候选满 10 由用户选中整套才写回、未选中组未进正向或反向，衣料哑光零镜面且褶皱限受力点 2–4 处，反向只取已写衣服的可崩反面；四视图时 `view_set` 与 `image_count` 一致、身份常量与整套造型逐图一致且背面细节只写背面、明细含「四视图一致性」行，多场景时 `look_count` 与 `look_variants[]` 齐全、身份常量跨场景一致而衣服妆发饰品按场景成套变化、明细逐场景一行（§3.25 与 `clothing-guide.md`）。用户提帅哥 / 男生 / 造型 / 妆容 / 怎么配好看 / 你推荐时 `slots.styling` 已确认且明细含「造型搭配」行：候选按 `styling-guide.md` §5 从好看池随机抽满 10 组（§4 难看组合已踢出）、每组附一句依据、正文编号 1–10 + 换一批、未用 4 项上限交互工具承载、Agent 未替用户拍板、用户选中才写回、男女妆容词库按性别气质分列（§3.22 与闸门 31/32）。画面含文案时 `slots.copy_source` 已定（用户提供则 `slots.copy_text` 逐字记录未润色；代写则 `slots.brand_context` 六项齐、`slots.copy_text` 已在 `CONFIRM` 获用户逐字认可）、`slots.copy_strategy` 已确认且明细含「品牌上下文 / 文案来源 / 文案策略」三行，先定载体再按载体写话术与排版、一个载体一个主诉求、无绝对化用语与编造数字（§3.17 与 `copywriting-guide.md`）。点名参数或效果词时 `slots.visual_params` 已确认、明细含「视觉参数组合」行，组合互斥已按 `visual-parameters.md` §4 检查；效果词对应的参数经候选批次由用户选定，非 Agent 自定。
9. 自检表逐条列出 1–35 号闸门通过 / 未通过及原因，未通过项已修正后再交付；用户未要求生成时第 29、30 条写「不适用（未进入 GENERATE）」；第 31 条核对 `CLARIFY` 每轮只问一个槽位且候选正文编号 1–10 未用 4 项工具承载，第 32 条核对造型推荐有据且难看组合未进池（不涉及人物标不适用），第 33 条核对人物国别 / 地域已显式指定、未默认欧美、风格与国籍分离、反向取反与多图身份常量一致（不含人物标不适用），第 34 条核对输出形态已分流且网页式 Prompt 完整、技术栈按效果最优且复杂页分层组合与层间接口写全（纯图片标不适用），第 35 条核对衣服细节全量落盘、衣服×妆发饰品成套联动、四视图 / 多场景一致性（无人场景标不适用）。
9.1 `delivery_form` 已落盘：`image` / `web` / `both`，用户没说产物时已在 `CLARIFY` 问过一次、未默认图片、未靠「网页封面图」字样猜；`web`/`both` 时 `web_slots` 必填项齐全、技术栈方案前置且经用户点名或固定 10 候选选中、未默认 React/WebGL，**已按 `web-prompt-guide.md` §3.0 给效果最优推荐 + 依据并写 `web_slots.engine_selection_basis`、未以轻量 / 好部署 / 成本低 / 写法简单 / 团队熟悉 / 兼容面广为由降档，用户选了效果更弱方案已给 A/B 且默认建议 A、坚持则写明效果代价**；**简单页 `tech_stack_mode: single`、复杂页多类效果同页共存时 `layered`（未硬用单一引擎、未把混合当兜底），`tech_stack_layers[]` 逐层写全 `{layer, effect, engine, basis, source, confirmed, interfaces}` 且分层一次一项、逐层定引擎一次一层、未一次抛整页清单、未由 Agent 自行分层写回，`stack_integration` 写全叠放 / 通信 / 加载降级 / 性能预算，用户坚持全站单引擎已给 A/B 默认 A 并写明哪层效果不达标（§3.0/§3.2）**；网页式 Prompt 按 `web-prompt-guide.md` §6 输出结构化骨架 + 反向约束清单（`platform_form: constraint_list`）、未混用图片 Negative 词，明细含「输出形态 / 技术栈方案 / 技术选型依据 / 技术栈分层 / 区块清单」五行（简单页分层行标不适用）；`both` 时两份 Prompt 各自明细 / 反向 / 自检、用户设计风格原文作共享常量分别落进两形态未被改写；默认止于 Prompt、未假装渲染（§3.24）。
10. **生成分支附加条件（仅在用户明确要求生成时检查；Prompt 交付不走本条）**：`generation.capability` 已按实际工具能力记录，四步全支持则 `stages[]` 含 `color_block` / `clay_model` / `line_art` / `final` 四项且逐项 `passed: true`，成图与前三阶段颜色 / 形体 / 细节一致；部分支持则 `degraded_stages` 非空且已说明、未声称全链路；完全不支持则无伪造中间图、已说明并按定稿 Prompt 出图。带水印工具 `generation.watermark.has_watermark: true` 且 `ratio_split: top3:bottom1`，底部 1/4 整段纯白、水印未压住主体、冲突文案已上移未删；无水印工具 `has_watermark: false` 且无人为留白。中间图只在 `output/stages/`，交付给用户的只有最终成图；阶段提示词未写入 `prompt.txt`、未展示。
