# 输出格式 — 平台 Prompt 模板

> 在 `COMPOSE` / `NEGATIVE` / `DELIVER` 状态加载。默认只输出一个平台；用户明确要求才做多平台对比。
> 通用结构：**正向平台 Prompt → 自动生成的反向提示词 → 中文参数明细 → 下一步动作**。正向 Prompt 分段，中英文分开。
> 反向提示词是每轮定稿的标配交付物，不是可选项；平台不支持负向字段时给「排除项 + 正向等价改写」。
> 绘图域中文明细必须含「镜头角度」与「情绪」两项；镜头角度＝景别+视角+焦段+景深，情绪＝光+色+构图的组合，不得空着或写「有氛围」。
> 主体/主视觉段必须含动作谓语（动态写起势→进行→余势）或明确静态呈现状态（悬浮角度+朝向+光线扫过），不得只堆名词；明细附「最终效果」（用户亲口）与「意图锚」两行，自检表列 1–20；一次出多张时逐张写清姿态/动作/表情，见 §7；**涉及人物时皮肤/衣物哑光 + 反向排人像反光崩点为无条件规则，见 `prompt-quality-rules.md` §3.8.1；比例/动作-身份/姿态-场景/衣物褶皱四项见 §3.12**。
> 以下模板只在 `CONFIRM` 两步通过后才使用：先复述「我理解你想要的是 XX，对吗？」获用户认可，再逐字问过「现在基本信息我都已经掌握了，是否需要出最终的 Prompt？」；复述被纠正、未答或要求补问时不得套用模板输出。
> **交付止于 Prompt**：以下模板输出完即停止，不生成成品。文末「下一步」只是给用户的选择提示，由用户决定并执行；Agent 不得把其中「生成」当作默认动作，也不得在用户未明确说「生成/出图/照这个做」时调用任何生成工具。

---

## 1. Midjourney

```
────────────────────────
🪄 神说 · Midjourney Prompt
────────────────────────

【主体描述 - 英文】
A young woman sitting by a window, gazing at the camera...

【镜头与角度 - 英文】
Eye-level medium shot, 85mm telephoto lens, shallow depth of field, clean background separation...

【光影氛围 - 英文】
Soft diffused natural light through a sheer curtain, warm 3200K tone...

【背景环境 - 英文】
Minimal bedroom, beige walls, small polaroid photos on a string...

【风格参数 - 英文】
Realistic photography, cinematic color grading, subtle film grain...

【情绪落点 - 英文】
Warm diffused light, low-saturation amber palette, calm negative-space composition, quiet comforting mood...

【MJ参数】
--ar 9:16 --s 200 --q 1

🚫 反向提示词（自动生成 · MJ 可直接粘贴）
--no blurry, watermark, text, extra fingers, deformed hands, cartoon

────────────────────────

📝 参数明细（中文）：
  镜头角度: 平视半身，85mm 中长焦，浅景深
  构图: 三分法，主体偏右
  主体: 年轻女性，凝视镜头，自然表情
  光影: 柔和窗光，3200K，右侧来光
  背景: 米白卧室，极简装饰
  色彩: 暖调低饱和
  画幅: 9:16 竖版
  情绪: 安静治愈（3200K 柔光 + 暖橙低饱和 + 留白构图）
  排除项: 用户显式「不要文字/水印」；风格相反项 cartoon；通用缺陷 blurry/畸形手

下一步？（由你决定，我在这等你） → ① 微调参数  ② 就按这个生成  ③ 存档偏好  ④ 重新开始
```

> `--v` 等版本号使用前按当前平台核对，不能确认就省略；`--no` 控制在 5–8 项，不堆砌。

---

## 2. 可灵（Kling）

```
────────────────────────
🪄 神说 · 可灵(Kling) Prompt
────────────────────────

【主体描述 - 中文】
年轻女性坐在窗边，凝视镜头，自然表情，米白色针织衫

【光影氛围 - 中文】
柔和窗光从右侧照入，3200K 暖调，人物明亮，环境柔和

【背景环境 - 中文】
极简卧室，米白墙面，墙上挂着一小串宝丽来照片

【风格参数】
写实摄影风格，电影级调色，轻微胶片颗粒

【可灵参数】
- 画面比例: 9:16（竖版）
- 生成模式: 精美 / 快速 / 极致（按当前平台实际选项确认）
- 画面数量: 1 / 2 / 4
- 参考强度: 无 / 低 / 中 / 高

🚫 反向提示词（自动生成 · 本平台无负向字段，不可直接粘贴）
排除项：模糊，变形，多余手指，水印，文字，卡通感
正向等价改写：画面清晰、人物结构自然、五指完整、无额外文字元素（追加到主体描述末尾）

📝 参数明细：
  镜头角度: 平视半身，85mm 中长焦，浅景深
  构图: 三分法，主体偏右
  光影: 柔和窗光，3200K
  色彩: 暖调低饱和
  情绪: 安静治愈（3200K 柔光 + 暖橙低饱和 + 留白构图）
  排除项: 用户显式「不要文字」；风格相反项卡通；通用缺陷模糊/畸形手

💡 视频模式追加：
- 运镜: 固定 / 推近 / 拉远 / 平移 / 环绕
- 时长: 按当前平台实际选项确认
- 描述: 在主体描述后追加「运镜：缓慢推近，聚焦人物面部」
- 视频反向项: 镜头抖动、跳帧、人物数量突变（同样改写为「运镜平稳、动作连贯、人物数量一致」）

下一步？（由你决定，我在这等你） → ① 微调  ② 就按这个生成  ③ 存档  ④ 重来
```

---

## 3. 即梦（Dreamina）

```
────────────────────────
🪄 神说 · 即梦(Dreamina) Prompt
────────────────────────

【场景描述 - 中文自然语言】
一位年轻女性坐在窗边，凝视镜头，米白色针织衫。柔和的窗光从右侧照入，暖色调，极简卧室背景，米白墙面挂着一小串宝丽来照片。

【风格选择】
- 风格类型: 写实摄影 / 动漫插画 / 3D 渲染 / 国风水墨 / 油画
- 风格强度: 低 / 中 / 高

【画面设置】
- 画面比例: 9:16 / 16:9 / 1:1 / 3:4
- 生成数量: 1 / 2 / 4
- 画质: 按当前平台实际选项确认

【参考图（可选）】
- 是否上传: 是 / 否
- 参考强度: 低（构图）/ 中（构图+色彩）/ 高（高度还原）

🚫 反向提示词（自动生成 · 本平台无负向字段，不可直接粘贴）
排除项：模糊，变形，多余手指，水印，文字，卡通感
正向等价改写：细节清晰、人物结构自然、五指完整、无额外文字元素

📝 参数明细：
  镜头角度: 平视半身，85mm 中长焦，浅景深
  构图: 三分法，主体偏右
  光影: 柔和窗光，暖调
  色彩: 低饱和暖色
  情绪: 安静治愈（3200K 柔光 + 暖橙低饱和 + 留白构图）
  排除项: 用户显式「不要文字」；风格相反项卡通；通用缺陷模糊/畸形手

下一步？（由你决定，我在这等你） → ① 微调  ② 就按这个生成  ③ 存档  ④ 重来
```

---

## 4. DALL·E 3

```
────────────────────────
🪄 神说 · DALL·E 3 Prompt
────────────────────────

【场景描述】
A young woman sitting by a window in a minimal bedroom, looking at the camera with a calm expression.

【光线与氛围】
Soft natural light from the right through a sheer curtain, warm 3200K tone, gentle shadows.

【细节补充】
Cream knit sweater, beige walls, a small string of polaroid photos, clean uncluttered composition.

【风格要求】
Realistic photography style, cinematic color grading, vertical composition, sharp focus.

🚫 反向提示词（自动生成 · DALL·E 3 无负向字段，不可直接粘贴）
排除项：blurry, deformed hands, watermark, text, cartoon
正向等价改写（写入描述）：sharp focus, natural hand anatomy, no text or watermark, realistic photography

────────────────────────

📝 参数明细（中文）：
  镜头角度: 平视半身，85mm 中长焦，浅景深
  构图: 三分法，主体偏右
  光影: 柔和窗光，暖调
  背景: 极简卧室
  情绪: 安静治愈（3200K 柔光 + 暖橙低饱和 + 留白构图）
  排除项: 通用缺陷 blurry/畸形手；风格相反项 cartoon

下一步？（由你决定，我在这等你） → ① 微调  ② 就按这个生成  ③ 存档  ④ 重来
```

> DALL·E 3 不用负面词字段；排除项必须写成正向描述，不得只给一串负向词。

---

## 5. Stable Diffusion

```
────────────────────────
🪄 神说 · Stable Diffusion Prompt
────────────────────────

【正向提示词 - Positive】
(masterpiece, best quality:1.2), half-body portrait, eye-level, 85mm telephoto, shallow depth of field, young woman by window, calm expression, cream knit sweater, soft window light, warm 3200K, minimal bedroom, beige wall, polaroid string, cinematic grading, warm low-saturation palette, quiet comforting mood, sharp focus

🚫 反向提示词（自动生成 · 可直接粘贴到 Negative 字段）
(worst quality, low quality:1.4), blurry, deformed hands, extra fingers, watermark, text, cropped, cartoon, anime

【推荐参数】
Steps: 30, CFG scale: 7, Sampler: DPM++ 2M Karras, Size: 768x1344

────────────────────────

📝 参数明细（中文）：
  镜头角度: 平视半身，85mm 中长焦，浅景深
  构图: 三分法，主体偏右
  光影: 柔和窗光，暖调
  情绪: 安静治愈（3200K 柔光 + 暖橙低饱和 + 留白构图）
  排除项: 通用缺陷 worst quality/畸形手/裁切；风格相反项 cartoon/anime

下一步？（由你决定，我在这等你） → ① 微调  ② 就按这个生成  ③ 存档  ④ 重来
```

---

## 5.1 海报 / 平面设计（命中海报域时替代通用绘图模板）

```
────────────────────────
🪄 神说 · 海报 Prompt（平台按用户指定）
────────────────────────

【主视觉与产品呈现】
Front-facing product hero shot, isolated on clean background...（正面实物图 / 场景图 / 局部特写，按用户指定）
动作/呈现状态：静态写 15° floating tilt, facing upper-left, 45° side light sweeping across the edge；运动主体写起势→击球→余势的动作过程，不得只写「产品居中」

【标题文案】
Headline "XXXX" integrated into the upper third, left-aligned, clear hierarchy...（按用户文案逐字写进 Prompt，让模型拼进完整画面）
（用户没给文案就追问；用户说「按主题你来拟」则自拟后写入。只有用户明确选后期排版时才改成 clear empty space reserved for headline）

【信息层级】
Product as single focal point, headline as secondary layer, date and logo as supporting elements...

【版式构图】
Left-aligned grid, editorial asymmetric layout, generous negative space >40%, top-to-bottom visual flow...

【字体气质】
Geometric sans-serif, bold weight, tight letter spacing（气质词，不指定字体文件）

【色彩】
Limited palette: deep navy primary, warm ivory secondary, single amber accent, high contrast...

【画幅与投放用途】
Vertical 3:4 social poster, safe margin for text overlay（按社媒/网页/印刷/户外切换）

【光影 / 镜头 / 情绪】
柔和侧光，3200K；平视产品特写，50mm，浅景深；安静高级（冷色对比 + 大留白 + 单一焦点）

【MJ参数】
--ar 3:4 --s 200 --q 1

🚫 反向提示词（自动生成 · 按平台形态）
--no illegible text, misspelled words, distorted product shape, deformed logo, cluttered layout, overlapping elements, no clear focal point, low contrast
（A 用户要文字、模型生成：只排 illegible text 等质量缺陷，绝不排 text；B 用户明确选后期排版：可排 text, letters, typography；用户明确不要文字：整表构件排除）

────────────────────────

📝 参数明细（中文）：
  主视觉与产品呈现: 正面透明底实物图，产品居中，15° 悬浮仰角朝向画面左上，45° 侧光沿边框扫过
  标题文案: 用户文案逐字写进 Prompt，模型一起生成；平台文字风险已提示，用户选 A（画面完整优先）
  信息层级: 产品为第一焦点 > 标题 > 日期/logo
  版式构图: 左对齐网格，大量留白 >40%，自上而下动线
  字体气质: 无衬线现代，粗字重，紧字距
  色彩: 深蓝主色 + 暖白辅色 + 琥珀强调色，高对比
  画幅与投放用途: 3:4 竖版，社媒投放，留文字安全边距
  光影: 柔和侧光 3200K
  镜头角度: 平视产品特写，50mm，浅景深
  情绪: 安静高级（冷色对比 + 大留白 + 单一焦点）
  背景: 纯色渐变，无杂物
  排除项: 文字乱码/产品变形/logo 变形（海报崩点）；用户未要文字
  最终效果: 让展会走过的人远远认出我们的扬声器、觉得品牌专业值得驻足（用户亲口，复述已认可）
  意图锚: 品牌宣传 / 扬声器产品 / 展会侧墙远距可读（user, purpose）；本轮漂移检查：逐项通过

自检结果：
  1 冲突已清空 ✓ ｜ 2 用户值未覆盖 ✓ ｜ … ｜ 11 继承已确认 ✓ ｜ 12 海报槽位齐全 ✓ ｜ 13 意图锚一致 ✓ ｜ 14 动作锚成立 ✓ ｜ 15 必填问完 ✓ ｜ 16 复述+确认 ✓ ｜ 17 效果锚成立 ✓ ｜ 18 组图差异锚（N=1 标不适用）｜ 19 人物反光边界（无人标不适用；有人必查哑光+反向崩点）｜ 20 人物呈现合理性（无人标不适用；有人必查比例/身份/场景/褶皱）
  （逐条列出 1–20，未通过项写一句原因；不得只写「已通过自检」）

下一步？（由你决定，我在这等你） → ① 微调版式/文案  ② 换平台  ③ 就按这个生成  ④ 存档
```

> 海报文字默认按用户文案写进 Prompt，让模型把文字拼进完整画面。平台生成文字可能乱码只作风险提示并给 A/B 选项，由用户决定；用户没选时维持 A，不得在背后默默改成留白或砍掉文字。

---

## 5.2 其他生图平台通用模板（豆包 / nano banana / ComfyUI / 未列平台）

> 不编造平台参数。按 `SKILL.md` §5.2 第 20 条的能力分类给结构，参数以平台当前实际界面为准。

**豆包（中文自然语言 + 独立负面词框）**

````
🪄 神说 · 豆包 Prompt

【正向 Prompt（中文）】
主体（含姿态/动作）：…
环境：…
风格：…
画质：…
关键特征用（括号）强化权重。

【负面提示词（可粘贴进平台「负面提示词」框）】
文字、水印、多余手指、畸形、模糊、低分辨率（按用户显式排除与正向取反增补）

【参数】
尺寸 / 风格 / 生成模式：按当前平台实际选项确认，不编造
````

**nano banana（Gemini，自然语言、无独立负向字段）**

````
🪄 神说 · nano banana Prompt

【正向 Prompt（清单式自然语言）】
主体：…（含姿态/动作）
目标：这张图要做什么用
参考规则：不可变项——人脸 / 产品 / logo / 材质 / 文字留白
编辑规则：只改 X，其余保持（多轮编辑时写）
风格：…
构图：…

【排除项（不可直接粘贴，须同时给正向等价改写）】
不要：…
正向等价改写：保持 …
````

> nano banana 的「参考规则」承载意图锚与组图共享常量；多轮编辑时把不可变项逐条写清，避免人脸 / 产品漂移。

**ComfyUI（节点工作流）**

````
🪄 神说 · ComfyUI 字段

【正向（Positive Prompt 节点）】
…关键词串…

【负向（Negative Prompt 节点）】
…关键词串…

【节点参数】
尺寸 / 采样器 / 步数 / CFG：按当前工作流节点实际选项确认
禁止：--ar、--s、--no 等其他平台的后缀参数
````

**未列出的平台**：按能力归入上述四类之一套用对应模板；无法确认参数就省略并标注存疑，不拒答、不臆造。

---

## 6. 多平台对比（仅用户要求时）

```
────────────────────────
🪄 神说 · 多平台版本对比
────────────────────────

【Midjourney 版本】
正向: A young woman by a window... --ar 9:16 --s 200 --q 1
反向: --no blurry, watermark, text, extra fingers（可直接粘贴）

【Stable Diffusion 版本】
正向: (masterpiece, best quality:1.2), ...
反向: (worst quality:1.4), blurry, ...（可直接粘贴）
推荐参数: Steps 30, CFG 7, DPM++ 2M Karras

【DALL·E 3 版本】
正向: A young woman sits by a window...
反向: 排除 blurry/text/cartoon → 改写为 sharp focus, no text, realistic（不可直接粘贴）

【平台差异说明】
MJ: 关键词 + 参数后缀，负向用 --no，控制在 5–8 项
SD: 正负向分离，可控性最高
DALL·E: 自然语言，负向必须转成正向描述

下一步？（由你决定，我在这等你） → ① 选一个平台深入  ② 微调  ③ 存档
```

---

## 7. 批量/系列方案（仅用户要求时）

> **禁止把同一条基础 Prompt 换机位/配色凑成 N 张**：那样人物姿态、动作、表情会全张一致，是缺陷。每张必须是独立可执行的正向 Prompt，差异由场景推导（见 `prompt-quality-rules.md` §3.11）。

```
────────────────────────
🪄 神说 · 组图方案（4 张，逐张独立）
────────────────────────

【共享常量（每张原样带入；主体身份要认得出是同一人）】
主体身份：__ ／ 风格：__ ／ 光色基调：__ ／ 场景世界：__ ／ 画幅：__

【图 1 · 起势】姿态__ ｜ 动作__ ｜ 表情__ ｜ 视线__ ｜ 景别视角__
正向：__（完整独立，含该张的动作谓语与光线扫过）
🚫 反向：__（本图崩点，如抬手→deformed hands）

【图 2 · 进行】姿态__ ｜ 动作__ ｜ 表情__ ｜ 视线__ ｜ 景别视角__
正向：__（完整独立，不写「同上」）
🚫 反向：__（本图崩点）

【图 3 · 余势】姿态__ ｜ 动作__ ｜ 表情__ ｜ 视线__ ｜ 景别视角__
正向：__
🚫 反向：__

【图 4 · 结果反应】姿态__ ｜ 动作__ ｜ 表情__ ｜ 视线__ ｜ 景别视角__
正向：__
🚫 反向：__

【差异依据（一句话场景逻辑）】这 4 张分别是 __→__→__→__，所以姿态/动作/表情各不相同：__

🚫 共用反向缺陷项（只此一份）：--no blurry, watermark, text, extra fingers（按平台形态输出）
【共用平台参数】--ar 9:16 --s 200 --q 1
```

- 每张正向独立成段、可单独丢给模型；共享常量只列一次但每张实际执行时都要带上，禁止写「其余同图 1」。
- 差异只能落在姿态/动作/表情/互动关系/景别上，且必须来自场景逻辑；只换配色或只换机位不算差异。
- 用户明确要「几张都同一姿势/同一表情」时，按其要求保持一致并在差异依据行注明「用户指定一致」，不判为缺陷。
- 任一变体正向变化都要同步更新该张的反向项；共用缺陷项不变。

---

## 8. 非绘图域的输出骨架

**视频分镜（预览阶段）**：

```
【镜头1】时长 __s ｜ 景别 __ ｜ 运动 __ ｜ 画面内容 __
【镜头2】...
【节奏】舒缓 / 平稳 / 紧凑 / 爆裂
【转场】硬切 / 溶解 / 匹配剪辑 / 故障
【色彩基调】...
【音效氛围】...

🚫 反向约束（自动生成 · 视频无负向字段，改写为正向要求）
排除：镜头抖动、跳帧、人物数量突变、画质模糊
正向等价改写：运镜平稳、动作连贯、人物数量一致、画面清晰
```

**网页结构化描述**：

```
【整页框架】类型 / 布局 / 色调 / 字体 / 交互基调 / 技术引擎
【区块清单】Hero → 关于 → 项目展示 → 联系
【区块N】高度 / 背景 / 布局 / 内容 / 间距 / 进入动效
【组件N】尺寸 / 形状 / 背景 / 边框 / 交互 / 排列
【动效N】触发 / 实现方式 / 数值参数 / 特有参数

🚫 反向约束清单（自动生成 · 非模型 Negative Prompt）
禁用：动效堆砌、低对比正文、超长首屏、未授权第三方依赖、无焦点导航
```

**文案**：

```
────────────────────────
神说 · [平台] 文案
────────────────────────
[标题/封面文案]
────────────────────────
[正文内容]
────────────────────────

📝 文案明细：
  受众: ...   调性: ...   结构: ...   CTA: ...

🚫 反向约束清单（自动生成 · 非模型 Negative Prompt）
禁用：绝对化用语、未核实数据、竞品贬损、关键词堆砌、与调性冲突的网络梗

下一步？（由你决定，我在这等你） → ① 微调段落  ② 换平台版本  ③ 存档  ④ 重来
```
