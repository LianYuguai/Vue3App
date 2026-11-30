# 项目文档

本目录记录 `vue3app` 的架构设计与开发约定。AI 编码助手的强约束速查版见根目录 [AGENTS.md](../AGENTS.md)。

## 文档列表

| 文档 | 适用场景 |
| --- | --- |
| [architecture.md](architecture.md) | 了解整体技术栈、应用启动链路、目录职责、构建与部署 |
| [routing-and-permission.md](routing-and-permission.md) | 新增页面/菜单、理解登录态与角色权限、排查 404 或菜单不显示 |
| [state-management.md](state-management.md) | 新增或修改 Pinia store、持久化字段 |
| [request-and-api.md](request-and-api.md) | 新增接口、调整拦截器、切换后端地址 |
| [mock.md](mock.md) | 编写/调试 Mock 数据、Mock 与真实后端切换 |
| [ui-components-and-charts.md](ui-components-and-charts.md) | 使用 Idux/Element Plus、图标、全局组件、ECharts/G2 图表 |

## 建议阅读顺序

1. [architecture.md](architecture.md) —— 先建立整体认知；
2. [routing-and-permission.md](routing-and-permission.md) + [request-and-api.md](request-and-api.md) —— 页面、权限、数据链路；
3. [mock.md](mock.md) —— 本地如何跑通数据；
4. [ui-components-and-charts.md](ui-components-and-charts.md) —— UI 与图表实现细节。

## 维护约定

- 文档描述的是当前代码的真实行为，不是目标架构；代码变更时同步更新对应文档。
- 新增模块时：在本文档列表补一行，并在 [AGENTS.md](../AGENTS.md) 的文档索引中登记。
- 已知问题统一维护在 [AGENTS.md](../AGENTS.md) 第 7 节，避免同一问题在多份文档中重复描述。
