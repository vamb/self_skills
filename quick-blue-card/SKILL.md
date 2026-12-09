---
name: quick-blue-card
description: 应用“实心深蓝高亮渐变背景色”卡片方案，适用于复用数字警员统计卡片的深蓝高亮背景。
---

# 实心深蓝高亮渐变背景色

用于深色科技风统计或重点卡片。复用现有主题能力；新 React 组件优先使用 styled-components，样式 props 用 `$` 前缀。只应用背景、边框与光效，不强制复制图标和布局。

深色主题：1px `rgba(75, 199, 255, .85)` 边框，12px 圆角；背景 `radial-gradient(ellipse at 15% 0%, rgba(15, 140, 255, .4), transparent 65%), linear-gradient(180deg, rgba(5, 49, 112, .94), rgba(4, 34, 79, .94) 65%, rgba(5, 75, 144, .92))`；阴影 `inset 0 0 15px rgba(16, 157, 255, .28), 0 0 9px rgba(0, 158, 255, .22)`。底边可用绝对定位伪元素：左右各留 12%，高 1px，背景 `linear-gradient(90deg, transparent, #82eaff, transparent)`；父容器设置相对定位和裁剪。

浅色主题：边框 `#b9ddf8`，背景 `linear-gradient(135deg, #f2f9ff, #e2f1ff)`，阴影 `0 3px 12px rgba(39, 125, 190, .08)`，底边光线使用 `#81c6fa`。根据目标卡片调整尺寸和内容。
