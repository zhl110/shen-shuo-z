# 快速参考 — 各工具 Prompt 语法速查

> ⚠️ 本文件参数是历史速查，不代表当前平台版本。生成前按平台当前文档核对；不能确认的版本号或参数一律省略或询问用户。

## Midjourney 语法

```
/imagine: [主体描述], [风格描述], [光线描述], [材质纹理], [环境], [画质参数] --ar [宽:高] --v [版本号] --s [0-1000] --style [参数]
```

| 参数 | 说明 | 常用值 |
|------|------|--------|
| `--ar` | 画面比例 | 16:9, 4:3, 1:1, 9:16, 3:2, 2:3 |
| `--v` | 模型版本 | 6, 6.1 |
| `--s` | 风格化程度(0-1000) | 默认100, 创意256-500, 狂野800+ |
| `--style raw` | 更真实、更少审美干预 | 人像/建筑时使用 |
| `--cw` | 角色权重(0-100) | --cref 配合使用 |
| `--iw` | 图权重(0.5-2) | --sref 配合使用 |

**画质通用词：** `ultra-detailed, 8K, photorealistic, hyper-realistic texture, cinematic lighting, sharp focus, high quality`

## DALL-E 3 语法

自然语言段落，**不要用逗号分隔的关键词模式**。需要完整场景描述：

```
A photorealistic [主体] in [风格], [动作/表情], [光线描述], in a [环境]. The [具体细节]. Shot on [镜头描述].
```

> DALL-E 3 擅长理解长段自然语言，画质词 `8K` `photorealistic` 等有效但不宜堆砌。

## Stable Diffusion 语法

**正向 Prompt**（逗号分隔的关键词）：
```
(masterpiece:1.2), (best quality:1.2), [主体], [风格], [光线], [环境], [细节词], [画质词]
```

**负向 Prompt**（防止崩坏的词）：
```
nsfw, lowres, bad anatomy, bad hands, text, error, missing fingers, extra digit, fewer digits, cropped, worst quality, low quality, normal quality, jpeg artifacts, signature, watermark, username, blurry
```

**常用参数：**
| 参数 | 说明 | 常用值 |
|------|------|--------|
| `steps` | 采样步数 | 20-40(推荐25-30) |
| `cfg` | 提示词相关性(1-30) | 7-12(推荐7.5) |
| `sampler` | 采样器 | DPM++ 2M Karras, Euler a |

## Runway Gen-3 / Pika 语法

简短描述为主的风格化句子：

```
Cinematic wide shot of [主体], [动作描述], slow motion, [氛围], volumetric lighting, 4K
```

> 视频生成不要写太长，重点在镜头运动和氛围词。
