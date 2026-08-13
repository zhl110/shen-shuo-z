# 网页交互/动效参考 — 效果到专业术语的映射

## 鼠标跟随效果

| 用户说的场景 | 专业描述 |
|------------|---------|
| 光晕跟随 | cursor-following radial gradient glow, soft circular light trail that follows mouse movement smoothly with easing |
| 粒子跟随 | interactive particle system that reacts to cursor position, particles attracted to or repelled by mouse, dynamic particle density near cursor |
| 拖尾效果 | cursor trail effect with diminishing opacity, trailing elements with staggered animation, mouse smear/stroke effect |
| 自定义形状 | custom SVG/Canvas element that tracks cursor position, shape follows pointer with spring physics |
| 磁吸跟随 | magnetic snap effect, element slightly lags behind then catches up, spring-based attraction to cursor |

### 各属性映射

| 用户说 | 专业词 |
|--------|--------|
| 即时跟随 | instant tracking, 1:1 cursor mapping, no latency, direct position sync |
| 延迟缓动 | delayed follow with easing, CSS transition with cubic-bezier, GSAP easeOut with duration |
| 惯性拖尾 | inertia-based trail with momentum, physics spring simulation, velocity-driven tail |
| 弹簧弹性 | spring physics, overshoot + settle, bouncy easing, elastic easeOut |
| 渐变色随坐标 | gradient driven by cursor coordinates, dynamic color interpolation based on X/Y position, ranged color mapping |
| 取背景色 | screen-color sampling, color picker from underlying DOM, background-aware color extraction |
| 全屏范围 | viewport-bound tracking, full-screen interactive zone, document-level mousemove listener |
| 限定容器内 | container-scoped tracking, element-bound mousemove area, clipped to parent bounding box |

## 滚动动效

| 用户说的场景 | 专业描述 |
|------------|---------|
| 视差滚动 | parallax scrolling with layered depth, multi-plane movement at different speeds, Z-depth parallax |
| 出场动画 | scroll-triggered reveal animation, fade-in on scroll into view, intersection observer entrance |
| 滚动驱动的进度条 | scroll-based progress indicator, reading progress bar, scroll-linked animation timeline |
| 视差层级数 | 2-layer / 3-layer / deep multi-layer parallax system, foreground/midground/background separation |

## 悬停动效

| 用户说的场景 | 专业描述 |
|------------|---------|
| 放大效果 | scale up on hover, CSS transform scale(1.05) with transition, smooth enlargement on pointer hover |
| 上浮效果 | elevation on hover, translateY lift with box-shadow depth increase, material design elevation |
| 描边发光 | glowing border on hover, animated stroke color + box-shadow glow, neon-border hover state |
| 翻转 | flip card on hover, 3D Y-axis rotation, backface visibility toggle, card flip animation |
| 展开详情 | expandable card on hover, height auto transition, content reveal with fade-in |

## 点击反馈

| 用户说的场景 | 专业描述 |
|------------|---------|
| 波纹扩散 | ripple effect on click, material design ripple, radial expanding wave from click origin |
| 粒子爆炸 | particle burst on click, confetti-style particle system triggered by click, explosive particle dispersion |
| 按钮按压 | button press effect, inset shadow on active, 3D button push effect, transform scale(0.95) on click |
| 变色反馈 | color flash on click, momentary hue shift then restore, click-activated color animation |

## 加载动效

| 用户说的场景 | 专业描述 |
|------------|---------|
| 骨架屏 | skeleton screen loading, shimmer placeholder animation, content-aware loading skeleton |
| 进度条 | progress bar, determinate/indeterminate loading bar, animated fill from left to right |
| 旋转加载 | spinning loader, rotating circle indicator, SVG animated spinner |
| 跳跳球 | bouncing dots loader, staggered bouncing animation, three dots with sequential delay |
