---
name: quick-unit-filter
description: 在前端列表页面创建或复用多级管控模式下的单位查询和警员锁定搜索条件，适用于用户要求复用警员列表多级管控筛选时。
metadata:
  short-description: 多级管控搜索条件组合
---

# 多级管控搜索条件组合

复用前检查目标页面的系统模式、接口参数和现有筛选行为，按照用户明确要求适配，不要未经核实假定接口字段一致。

以 quickbot_website_pro 的 `src/pages/policeManage/PoliceManagePage.tsx`、`PoliceManageConstant.ts` 和 `src/services/CtlCenter/AppMgt.js` 为参考：

- 仅前端处于多级管控（multi）模式时，直接显示“单位查询”和“警员锁定”；不展示独立的隶属关系筛选，也不依赖先选从属。
- 应用选项由 `appSelect()` 请求 `/center/app-info/select` 获取，包含直属和从属应用，以 `appKey` 为选项值。请求失败时选项为空。下拉框 placeholder 为“单位查询”，列表项仅显示应用名称，不显示应用图标或隶属关系标签。`manage=1` 为直属，`manage=0` 为从属。
- 单位查询支持输入，使用 300 毫秒防抖，在已加载的应用列表中对 `appKey`、`name`、`organizationCode`、`organizationName` 和 `manage` 对应的中文标签“直属/从属”做忽略英文大小写的包含匹配。清空输入恢复所有选项；选中应用向列表接口传 `appKey`，清除应用移除该条件。输入搜索文字本身不查询目标列表。
- 每个应用选项整行使用 Ant Design `Tooltip`，悬停展示单位编码（`appKey`）、单位名称（`name`）、单位属性（`manage` 对应的直属/从属中文标签）和单位类型（`organizationName`）；缺失值显示占位符。
- 警员锁定选项来自 `RPA_LOCK_LIST`：锁定 `locked=1`、未锁定 `locked=0`，允许清除。它独立于应用筛选。
- 警员列表选项变化时立即请求 `/ad-person/front/page`，保留其他条件并重置到第一页、每页 12 条；查询按钮按当前条件重新请求。其他页面沿用自身查询和分页约定，除非用户要求照搬。
- 核对目标列表服务是否支持 `appKey`、`locked` 及对应值，未选条件不发送有效筛选值。验证多级管控和普通模式的显示、应用选项悬浮提示及五项匹配、清除、锁定筛选与实际请求参数。
