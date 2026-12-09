---
name: quick-link-text
description: 为深色主题中的可悬浮提示或链接文案应用项目统一的青蓝色交互文字样式，参考执行器详情工作状态时间；适用于用户要求复用“暗色模式link文案”样式时。
metadata:
  short-description: 暗色模式link文案
---

# 暗色模式 link 文案

在 quickbot_website_pro 中，参考 `src/pages/rpa/rpa_manage/components/RPAViewModal.jsx` 的工作状态时间，以及 `src/theme/AppThemeProvider.tsx` 中的 `ctl-unit` 全局样式。优先为需要表达可悬浮或可交互的实际文本复用 `ctl-unit`：深色主题默认青蓝色 `#22c7ff`，悬停变浅并带轻微蓝色文字光晕；浅色主题使用项目已有的蓝色状态。保留原有 Tooltip 和数据逻辑。

检查父级的主题选择器是否覆盖文字颜色；需要时缩小局部选择器的作用范围，保证目标文字与参考样式一致。长文字可省略并在 Tooltip 中展示完整内容；不将静态占位符伪装为可点击操作。遵循项目组件样式和深浅主题约定，检查所有要求的显示位置。
