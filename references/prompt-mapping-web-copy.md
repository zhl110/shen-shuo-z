# 网页/文案 Prompt 参考

## 网页技术实现映射

### 引擎/框架 → 专业描述

| 用户说 | 专业描述 | 适用场景 | 难度 |
|--------|---------|---------|------|
| 纯HTML/CSS/JS | vanilla HTML/CSS/JavaScript, no framework | 简单展示页/落地页 | 轻量 |
| React | React 18+ component-based SPA | 复杂交互/数据驱动 | 标准 |
| Vue | Vue 3 Composition API SPA | 中文生态/渐进式 | 标准 |
| Three.js | Three.js WebGL, 3D scene, PBR materials | 3D 可视化/星球/产品展示 | 完整 |
| Canvas | Canvas 2D API, requestAnimationFrame | 2D 动画/游戏/粒子 | 标准 |
| GSAP | GSAP ScrollTrigger/Timeline, CSS animations | 滚动动效/复杂时间线 | 标准 |
| 纯CSS | CSS animations/transitions, no JS | 微交互/简单动效 | 轻量 |

### 视觉风格 → 专业描述

| 用户说 | 专业描述 | 关键词 |
|--------|---------|--------|
| 写实 | photorealistic, real textures, PBR shading | NASA纹理, Unsplash, 真实材质 |
| 卡通 | flat design, cartoon style, bold outlines | 扁平, 描边, 高饱和 |
| 低多边形 | low-poly, faceted geometry, flat shading | 三角面, 简约3D, 几何感 |
| 像素风 | pixel art, retro, 8-bit aesthetic | 像素网格, 限定色板, CRT |
| 手绘风 | hand-drawn, sketch, organic lines | 不规则线条, 纸质纹理, 铅笔 |
| 线框/极简 | wireframe, minimal, thin lines | 几何骨架, 大量留白, 单色 |

### 纹理来源 → 专业描述

| 用户说 | 专业描述 | 推荐来源 |
|--------|---------|---------|
| 真实素材 | real-world textures, satellite imagery | NASA Blue Marble, Unsplash, Pexels |
| 程序化生成 | procedural texture, noise-based, fBm | Simplex noise, SVG filters, CSS gradients |
| AI生成 | AI-generated texture, stable diffusion | Midjourney texture pack, SD inpaint |
| 用户提供 | custom texture from user assets | 用户上传图片 |
| 不需要 | flat colors only, no texture | CSS solid/gradient colors |

### 部署约束 → 专业描述

| 用户说 | 专业描述 | 技术影响 |
|--------|---------|---------|
| 无限制 | deploy anywhere, full flexibility | 可用任何技术栈 |
| 静态托管 | static hosting (Vercel/Netlify/GitHub Pages) | 无服务端，纯前端 |
| 本地服务器 | requires local HTTP server | ES Module 依赖，需 python -m http.server |
| 嵌入iframe | iframe-embeddable, cross-origin safe | 需处理 CORS，无 cookie 依赖 |
| 微信/H5 | WeChat mini-browser compatible | 部分 API 受限，需 polyfill |

### 实现难度 → 参数深度映射

| 难度 | prompt 复杂度 | 包含内容 | 省略内容 |
|------|-------------|---------|---------|
| 轻量 | 单文件HTML, ≤200行 | 核心布局+基础样式+简单交互 | 着色器/后处理/响应式/动画库 |
| 标准 | 项目结构, 500-1000行 | 完整布局+组件+基础动画+响应式 | 自定义着色器/性能优化 |
| 完整 | 完整项目, 1000+行 | 全量功能+着色器+后处理+优化 | 极限性能调优/自定义引擎 |
| 极致 | 完整项目+自定义引擎 | 全部+自定义渲染管线+极限优化 | 无 |

## 文案 Prompt 参考 — 调性/结构/平台到专业词的映射

## 文案调性映射

| 用户说 | 专业调性描述 | 示例关键词 |
|--------|------------|----------|
| 幽默 | witty, conversational, playful tone, puns, relatable, self-aware | 算了/懂的都懂/翻车 |
| 权威 | authoritative, professional, data-driven, confident, industry-leading | 权威认证/行业标杆/十年深耕 |
| 温暖 | warm, empathetic, caring, supportive, inclusive | 陪伴/理解/呵护/每一步 |
| 激进 | bold, provocative, challenger brand, direct | 颠覆/重新定义/告别/别再 |
| 佛系 | chill, low-key, gentle, non-pushy | 随意/刚刚好/自然地 |
| 文艺 | poetic, evocative, atmospheric, sensory | 像诗一样/静谧/流淌/沉浸 |
| 诚恳 | sincere, honest, transparent, straightforward | 说真话/不装/实话实说 |
| 科技感 | tech-forward, futuristic, innovative, cutting-edge | 量子/算力/智能/重构 |
| 反差萌 | gap moe, unexpected contrast, cute + cool, juxtaposition | 硬核可爱/反差/你以为…其实… |
| 故事型 | narrative-driven, storytelling, emotional arc, character journey | 那一年/后来/直到… |

## 常见文案结构模板

| 类型 | 结构 | 适用场景 |
|------|------|---------|
| AIDA | Attention → Interest → Desire → Action | 广告、销售页 |
| PAS | Problem → Agitate → Solution | 痛点营销、转化页 |
| FAB | Feature → Advantage → Benefit | 产品说明、功能页 |
| 4P | Picture → Promise → Prove → Push | 品牌故事、官网首页 |
| 故事型 | Hook → Conflict → Resolution → Moral | 品牌叙事、公众号 |
| 反转型 | Expectation → Twist → New Truth | 社交媒体、短视频 |
| 清单体 | Title → Items → Summary → CTA | 小红书、知乎 |
| 问答体 | Question → Answer → Proof → CTA | 知乎、FAQ |
| 数字型 | Number + Adjective + Promise + Reason | 标题党、点击率优化 |

## 结构深化：AIDA 各层选项

| 层级 | 深化方向 | 选项 |
|------|---------|------|
| **Attention** | 开头方式 | 数字开头(「90%的人…」) / 反常识(「越贵越不值？」) / 提问(「你是不是也…？」) / 痛点直击(「受够了…？」) / 悬念(「最后一天，我决定了…」) |
| **Interest** | 展开方式 | 数据支撑(权威背书) / 故事引入(个人经历) / 类比联想(你一定经历过…) / 热点关联(最近XX…) |
| **Desire** | 激发渴望 | 场景描绘(想象一下…) / 社会证明(已有XX人使用) / 稀缺感(仅剩XX个) / 对比(以前vs现在) |
| **Action** | 促进行动 | 直接CTA(立即XX) / 降低门槛(免费试用) / 限时激励(今天XX折) / 社交激励(邀请好友) |

## 结构深化：PAS 各层选项

| 层级 | 深化方向 | 选项 |
|------|---------|------|
| **Problem** | 痛点定义 | 问句直击(「还在为XX烦恼？」) / 场景还原(「每次XX的时候…」) / 数据冲击(「80%的人都…」) |
| **Agitate** | 放大痛苦 | 后果推演(「如果不改变…」) / 对比伤害(「别人已经…你还在…」) / 情绪共鸣(「我懂那种感觉」) |
| **Solution** | 解决方案 | 产品直接切入 / 步骤拆解(「只需要3步」) / 故事带入(「直到我发现了…」) |

## 平台适配速查

| 平台 | 格式要求 | 风格倾向 | 算法友好要素 |
|------|---------|---------|-------------|
| **公众号** | 标题30字内 / 正文2000-5000字 / 封面图900×383 | 深度/干货/故事 | 完读率、在看、转发 |
| **小红书** | 标题20字内带emoji / 正文300-800字 / 6-9张图 | 口语/种草/清单 | 收藏率、搜索关键词 |
| **抖音** | 口播文案15-60字 / 字幕关键词突出 | 节奏快/口语/反差 | 完播率、评论、分享 |
| **微博** | 140字内 / 带话题标签 / 配图1-9张 | 热点/段子/观点 | 转评赞、话题热度 |
| **LinkedIn** | 标题清晰 / 正文1300字内 / 专业配图 | 专业/数据/案例 | 阅读量、评论质量 |
| **知乎** | 回答1000-3000字 / 专业深度 / 可配图 | 理性/论证/干货 | 赞同数、收藏数 |
| **Twitter/X** | 280字符内 / 可串发 / 带话题 | 简洁/锐利/即时 | 转发、引用、回复 |

## 平台递归深化示例

**选「小红书」→ 深化追问链：**

| 参数 | 选项 |
|------|------|
| **封面标题风格** | 数字型(「5个方法…」) / 悬念型(「后悔没早知道…」) / 对比型(「XX vs XX」) / 干货型(「保姆级教程」) |
| **正文结构** | emoji分段(每段一个emoji开头) / 口语化(像朋友聊天) / 干货清单(1234列) / 故事+干货混合 |
| **标签策略** | 热门标签(百万级) / 长尾标签(精准人群) / 品牌标签(自创) / 蹭热点标签 |
| **互动引导** | 提问(「你们觉得呢？」) / 投票(「A还是B？」) / 求分享(「转发给需要的人」) / 征集(「评论区说说你的经历」) |

**选「公众号」→ 深化追问链：**

| 参数 | 选项 |
|------|------|
| **标题类型** | 数字型(「3个真相」) / 悬念型(「最后一条颠覆认知」) / 利益型(「看完省XX元」) / 共鸣型(「你是不是也…」) |
| **正文节奏** | 短段落(每段2-3句) / 故事+金句交替 / 干货密集(每段一个要点) / 大量留白 |
| **排版风格** | 极简(纯文字) / 分割线点缀 / 小标题加粗 / 引用框高亮 |
| **结尾设计** | CTA直接引导 / 金句收尾 / 开放式提问 / 下期预告 |

## SEO 关键词融入方式

| 融入位置 | 说明 | 示例 |
|---------|------|------|
| 标题包含 | 核心关键词出现在标题前15字 | 「**小红书运营**技巧：5个方法让你…」 |
| 首段出现 | 第一段自然融入主关键词 | 「今天分享**小红书运营**的实战经验…」 |
| 小标题覆盖 | 每个小标题包含一个长尾词 | 「**小红书涨粉**方法」「**小红书变现**路径」 |
| 文末总结 | 结尾段落再次提及 | 「以上就是**小红书运营**的核心要点…」 |

## 文案输出格式

```
────────────────────────
神说 · [平台] 文案
────────────────────────
[标题/封面文案]
────────────────────────
[正文内容]
────────────────────────

📝 文案明细：
  受众: ...
  调性: ...
  结构: ...
  平台: ...
  CTA: ...

下一步？ → ① 微调某个段落  ② 换个平台版本  ③ 存档偏好  ④ 重新开始
```
