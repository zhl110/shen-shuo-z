# 🪄 神说要有光 (shen-shuo-z)

> 「小白说大白话，神说出专业 Prompt」——你的想法由神说翻给 AI 听。

一个 **Prompt 翻译引擎** Skill：用户说大白话，它输出专业 Prompt。覆盖 **绘图 / 视频 / 网页 / 文案** 四域，支持 **引导 / 快速 / 迭代** 三种模式，内置递归深化机制确保参数完整、智能补全与参数冲突检测，并提供 Prompt 精细化指南 8 维度。

## 功能亮点

- 🎨 **四域覆盖**：绘图、视频、网页、文案的 Prompt 翻译
- 🧭 **三种模式**：
  - **引导模式**：逐项引导用户确认参数，适合需求模糊
  - **快速模式**：一句话直接出完整 Prompt，适合需求明确
  - **迭代模式**：基于产出继续深化精炼
- 🔁 **递归深化**：确保每个关键参数都被覆盖，不遗漏
- ⚡ **智能补全**：用户没提到的参数自动补全合理默认值
- 🚫 **冲突检测**：自动发现并处理互斥参数
- 📖 **Prompt 精细化指南**：8 维度打磨 Prompt 质量

## 目录结构

```
shen-shuo-z/
├── SKILL.md                      # Skill 主定义
├── _meta.json                    # 元数据
├── profiles/
│   └── example.json              # 风格偏好档案示例
└── references/
    ├── prompt-mapping-drawing.md       # 绘图域 Prompt 映射
    ├── prompt-mapping-video.md         # 视频域 Prompt 映射
    ├── prompt-mapping-web-copy.md      # 网页/文案域 Prompt 映射
    ├── prompt-mapping-interaction.md   # 交互引导映射
    ├── tool-syntax.md                  # 工具语法参考
    └── tools-index.md                  # 工具索引
```

## 安装

将本目录放入你的 Agent Skill 目录（如 `~/.claude/skills/` 或 project 的 `skills/`），重启 Agent 即可启用。

## 使用

说出一句大白话描述你的想法，例如：

> 我想要一张夕阳下的猫站在窗台的插画

神说会引导你确认参数并输出可直接用于 Midjourney / Stable Diffusion / DALL-E / 可灵 / 即梦 等工具的专业 Prompt。

## 工作产物

运行时会在目标目录创建 `.shen-shuo/` 工作区，自动保存会话、Prompt 成品与偏好档案（`profiles/`）。

## 许可证

[MIT](./LICENSE)

Copyright (c) 2026 zhl110