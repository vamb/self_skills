---
name: quick-unit-group-filter
description: 在前端列表中复用真实单位分组的查询筛选，使用 application-unit/select 获取单位并向列表接口传 unitId；适用于用户要求按单位分组筛选的页面，不用于按上报应用 appKey 筛选。
metadata:
  short-description: 真实单位分组查询筛选
---

# 真实单位分组查询筛选

在 quickbot_website_pro 中，以 `src/pages/policeManage/PoliceManagePage.tsx`、`src/pages/policeManage/PoliceManageConstant.ts` 和 `src/services/CtlCenter/ApplicationUnit.ts` 为参考。先核对目标列表接口支持的单位字段、显示条件和现有分页行为；不要把应用 `appKey` 当作单位 ID。

- 复用 `selectApplicationUnits()` 请求 `/application-unit/select`，选项值使用单位 `id`，显示 `name`；响应还包含 `areaCode` 和 `areaName`。请求失败时选项为空。下拉提示为“单位查询”，允许清除和输入搜索。
- 对已加载单位的 `name` 进行忽略英文大小写的包含匹配，输入使用 300 毫秒防抖；清空输入立即恢复全部选项。搜索文字只过滤选项，不触发目标列表请求。
- 使用 Ant Design `Tooltip` 包裹整行选项，悬停显示完整“单位名称”和“所属区域”（`areaName`）；缺失值使用 `--`。长名称省略显示。
- 选中后向目标列表请求传 `unitId`，清除后不传有效单位条件；同步维护查询状态和服务的参数类型。选项值类型与接口 ID 保持一致，避免数字和字符串不匹配。
- 保留其他筛选和页面自身的分页约定；筛选变化时重置第一页并立即查询。警员列表 `/ad-person/front/page` 沿用每页 12 条的既有行为，只在多级管控模式下显示该筛选；“警员锁定”独立保留，不因使用本技能而额外添加。
- 处理异步加载失败、组件卸载和过期请求；不得因为替换筛选选项而删除其他功能使用的上报应用数据。

完成后检查：模式显示、按名称防抖匹配与清空、选项悬停、选择和清除后的实际 `unitId` 请求参数、其他条件与分页是否保留。此技能针对真实单位分组；旧 `quick-unit-filter` 描述的是应用 `appKey` 筛选，两者不可混用。
