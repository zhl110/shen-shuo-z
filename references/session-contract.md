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
  "mode": "guided",
  "platform": "midjourney",
  "image_count": 4,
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
      {"name": "年轻女性", "type": "person", "source": "user", "attributes": {"identity": "品牌模特", "appearance": "25 岁、五官柔和", "hair": "深棕长直发", "body_type": "匀称（A 胖瘦量级）", "body_shape": "S 型沙漏：肩臀平衡、腰明显细（B 体型分布）", "body_proportion": "时尚 8 头身 + 三七分高腰线（C）：long legs starting high on the torso, natural joint placement", "clothing": "浅色西装套裙、哑光面料", "pose": "侧躺凝视镜头", "expression": "微笑", "state": "放松", "age_tier": "青年", "skin_texture": "smooth youthful skin, fine natural texture, even tone, matte；痣 1 颗、无斑、青筋不写", "face_shape": "鹅蛋脸、清晰下颌线", "mole_details": {"location": "外眼角下方", "size": "米粒大（约 2mm）", "color": "深褐", "count": 1, "effect": "泪痣、点睛"}, "distinctiveness": ["单眼皮", "眼距略宽"]}},
      {"name": "扬声器", "type": "product", "source": "user", "attributes": {"category": "书架音箱", "shape": "长方体木质箱体", "color": "胡桃木色", "material": "木纹+金属网罩", "presentation": "场景中置于展台"}}
    ],
    "anchor_relation": "人物在后侧躺，产品在前展台上，人物视线落向产品；第一焦点为产品"
  },
  "slots": {
    "subject": {"value": "年轻女性，侧躺，凝视镜头", "source": "user", "confirmed": true},
    "style": {"value": "写实摄影", "source": "user", "confirmed": true},
    "camera": {"value": "平视半身，85mm 中长焦，浅景深", "source": "user", "confirmed": true},
    "lighting": {"value": "45° 前侧柔光，1:2，3200K", "source": "user", "confirmed": true},
    "scene_relation": {"value": "暖米白穿搭呼应米白墙面；窗光落左脸颊（人物哑光）；杯在手边桌上；主体约占 1/2；背景减饱和不抢焦点", "source": "user", "confirmed": true},
    "skin_texture": {"value": "青年档：smooth youthful skin, fine natural texture, even tone, matte；痣 1 颗、无斑、青筋不写；反向排 bulging veins / age spots / rough skin texture", "source": "user", "confirmed": true},
    "beauty_details": {"value": "鹅蛋脸+清晰下颌线；外眼角下方米粒大深褐泪痣 1 颗、无其他痣；单眼皮+眼距略宽 → 清冷有记忆点、非通用网红脸", "source": "candidate", "confirmed": true},
    "body_proportions": {"value": "A 匀称量级 + B S 型沙漏 + C 时尚 8 头身 / 三七分高腰线；正向 high waistline, long legs starting high on the torso, natural joint placement；反向排 short legs / low waistline，禁排 elongated limbs（用户要长腿）", "source": "candidate", "confirmed": true},
    "brand_context": {"value": "Ruiyin / 专业稳重 / 主打扬声器 / 外贸参展 / 采购商 / 让观众驻足", "source": "user", "confirmed": true},
    "copy_source": {"value": "user", "source": "user", "confirmed": true},
    "copy_strategy": {"value": "载体=展会侧墙；目标=远距认出品牌并驻足；话术=一句主张+单一产品远读；尺度=无绝对化与编造数字；未混用其他载体策略", "source": "user", "confirmed": true},
    "visual_params": {"value": "85mm + 平视 + 45° 柔光 1:2 + 3200K + f/2 浅景深；无互斥", "source": "user", "confirmed": true},
    "mood": {"value": "安静治愈（3200K 柔光 + 暖橙低饱和 + 留白）", "source": "user", "confirmed": true},
    "exclusions": {"value": ["文字", "水印"], "source": "user", "confirmed": true}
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
| `slots.scene_relation` | 主体+环境同框时必填；色彩/质感/光线/道具呼应至少一项 + 人景主次占比 + 空间层次 | 观感项须用户确认或经具象候选选中，禁止「场景标配」脑补；人物外观（穿搭/发型发色/身材三轴/状态神情）写入 `intent.anchors[].attributes`，同一锚点槽内一次结构化追问，不按子项追加次数；见 `prompt-quality-rules.md` §3.14 |
| `slots.body_proportions` | 含人物时必填；A 胖瘦量级 + B 体型分布（S 型/漏斗/梨/苹果/矩形/倒三角）+ C 头身比与视觉腰线/腿身比 | 三轴都须用户点名或经具象候选选中，Agent 不自行选美、不默认拉腿；只写「匀称」不算身材填完；长腿档正向写关节锚（`natural joint placement, anatomically coherent limbs`）、反向禁排 `elongated limbs` 改排 `disjointed joints, uneven leg length`；多图/四视图作身份常量逐视图一致；写入 `intent.anchors[].attributes.body_type` / `body_shape` / `body_proportion`；见 `prompt-quality-rules.md` §3.18 与 `body-proportions.md` |
| `slots.skin_texture` | 含人物时必填；年龄档 + 正向皮肤词 + 反向老化崩点 + 痣/斑/青筋预算 | 年龄档属观感项，须用户确认或经具象候选选中，Agent 不自行判青年；青年档光滑细腻哑光、痣 1–2 颗、无斑、青筋极轻微或不写；「水嫩/光滑」仍是零镜面纹理诉求；写回人物锚点 `attributes.age_tier` / `attributes.skin_texture`；见 `prompt-quality-rules.md` §3.8.2 |
| `slots.beauty_details` | 用户提外貌 / 痣 / 脸型 / 模特脸时必填；脸型 + 痣四要素 + 辨识度维度 + 气质依据 | 全是观感项，须用户点名或经具象候选选中，Agent 不裁决美不美、不生成通用网红脸；模特脸 / 高级脸拆成 ≥2 项可判据维度；痣数守 §3.8.2 年龄档预算；写回人物锚点 `attributes.face_shape` / `attributes.mole_details` / `attributes.distinctiveness`；素材见 `beauty-details.md`，规则见 §3.16 |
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
| `negative_prompt.platform_form` | `negative_field` / `suffix` / `unsupported` / `constraint_list` | 决定输出形态 |
| `negative_prompt.pasteable` | true / false | 不可粘贴平台必须同时有 `positive_rewrite` |
| `negative_prompt.sources` | 数组 | 四类来源标记，便于追溯 |
| `negative_prompt.consistent_with` | 整数 | 对应的正向版本号；正向变更未重算视为未完成 |

---

## 3. 写回时机（强制）

| 触发 | 立即动作 |
|------|---------|
| 新建会话 | 建目录 + 建三份空文件 + 写 `status: IDLE` |
| 检测到同目录历史会话 / 存档 | 只登记为「可沿用候选」，最多问一句；**不写 `slots`、不建续用态**；只有用户显式说沿用才载入对应 `session.json` 或存档 |
| `CAPTURE` 抽取用户原话 | **先写 `intent.verbatim`（逐字）、`intent.essentials`、`intent.desired_effect: null`、`intent.anchors`（逐字拆出全部用户点名锚点）**，再抽槽位；海报按用途表补 `source: purpose` 项 |
| `CLARIFY` 第一问拿到效果 | 写 `intent.desired_effect`（用户亲口，不得是 Agent 反推）；形容词/风格名不算，继续追问到可感知成效 |
| 用户答完人物锚点 / 背景的结构化清单 | 写 `intent.anchors[].attributes`（`hair` / `body_type` / `body_shape` / `body_proportion` / `clothing` / `state` / `age_tier` / `skin_texture` 等）、`slots.skin_texture`（年龄档+皮肤词+预算）、`slots.body_proportions`（三轴档位+关节锚+反向边界）与 `slots.scene_relation`（呼应 / 占比 / 层次）；同一槽内一次追问不按子项计数，用户答不出的子项才单独走候选批次并写回 `candidate_history` |
| 用户确认年龄档或经候选选中 | 写 `intent.anchors[].attributes.age_tier` 与 `slots.skin_texture`（`source: user` / `candidate`，`confirmed: true`）；用户喊停或 12 问到顶仍未定档才按青年默认并标 `assumption`；正向变更时重算皮肤反向崩点 |
| 用户确认脸型 / 痣 / 辨识度或经候选选中 | 写 `intent.anchors[].attributes.face_shape` / `mole_details`（位置+大小+颜色+数量+effect）/ `distinctiveness` 与 `slots.beauty_details`，标 `source: user` / `candidate`、`confirmed: true`；用户未点名不得由 Agent 代填，喊停到顶则在明细标 `assumption: 外貌细节未确认` 且正向不写具体痣位与脸型词 |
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
8. 主体与环境同框时 `slots.scene_relation` 已确认且明细含「人景呼应」行；人物锚点 `attributes` 含穿搭 / 发型发色 / 身材三轴（胖瘦 / 体型 / 比例）/ 状态神情（或用户明示不需要的注明）。含人物时 `slots.skin_texture` 已确认、明细含「皮肤质感」行，年龄档经用户确认或候选选中（未定档走青年默认并标 `assumption`），正向皮肤词与反向老化崩点按档写全、痣/斑/青筋预算合规。含人物时 `slots.body_proportions` 已确认、明细含「身材比例与体型」行，A 胖瘦 / B 体型 / C 头身比与腰线三轴均经用户点名或候选选中（只写「匀称」不算齐全）、未自行选美或默认拉腿；长腿档正向含关节锚且反向未排 `elongated limbs`，多图 / 四视图比例体型一致。用户提外貌 / 痣 / 脸型 / 模特脸时 `slots.beauty_details` 已确认、明细含「美貌细节」行，脸型与痣四要素经用户点名或候选选中、模糊审美词已拆成 ≥2 项可判据维度、未生成通用网红脸、痣数未超年龄档预算、多图身份特征一致。画面含文案时 `slots.copy_source` 已定（用户提供则 `slots.copy_text` 逐字记录未润色；代写则 `slots.brand_context` 六项齐、`slots.copy_text` 已在 `CONFIRM` 获用户逐字认可）、`slots.copy_strategy` 已确认且明细含「品牌上下文 / 文案来源 / 文案策略」三行，先定载体再按载体写话术与排版、一个载体一个主诉求、无绝对化用语与编造数字（§3.17 与 `copywriting-guide.md`）。点名参数或效果词时 `slots.visual_params` 已确认、明细含「视觉参数组合」行，组合互斥已按 `visual-parameters.md` §4 检查；效果词对应的参数经候选批次由用户选定，非 Agent 自定。
9. 自检表逐条列出 1–23 号闸门通过 / 未通过及原因，未通过项已修正后再交付。
