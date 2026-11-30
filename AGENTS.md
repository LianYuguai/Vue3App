# AGENTS.md

面向 AI 编码助手（以及新加入的开发者）的项目协作规范。修改代码前请先读完本文；更细的模块说明见 [docs/README.md](docs/README.md)。

## 1. 项目速览

- 名称：`vue3app`（东电电子设备数据面板 Demo）
- 形态：纯前端 SPA，Hash 路由；开发期通过 `./mock` 前缀走本地 Mock，生产期请求真实后端
- 技术栈：Vue 3.2（`<script setup>` + TypeScript）、Vite 2.9、Pinia 2、Vue Router 4、Idux 1.2（主 UI 库）、Element Plus 2.2（少量组件）、ECharts 5.4、@antv/g2 4.2、Less
- 语言与风格：源码注释与页面文案以中文为主；ESLint 使用 `standard` + `plugin:vue/vue3-strongly-recommended`

## 2. 常用命令

```bash
yarn dev        # 启动开发服务器，默认 http://localhost:8000
yarn build      # vue-tsc --noEmit 类型检查 + vite build
yarn preview    # 预览构建产物
yarn lint       # eslint 检查并自动修复 src 下的 js/jsx/ts/tsx/vue
```

包管理器为 **yarn**（仓库内为 `yarn.lock`）。提交前至少保证 `yarn lint` 与 `yarn build` 通过。

## 3. 目录地图

```
├── index.html / i-index.html   # 双入口（构建产物 main / imain）
├── vite.config.ts              # 端口、代理、Mock、自动导入、SVG 图标、Less 变量注入、base href 注入
├── mock/                       # vite-plugin-mock 的 Mock 数据（JS，非 TS）
├── nginx/ + Dockerfile         # 生产静态部署
└── src/
    ├── main.ts                 # 应用入口：Pinia → Idux → Router → 全局组件
    ├── App.vue                 # 仅承载 <router-view />
    ├── idux.ts                 # Idux 全量注册 + 图标定义
    ├── api/                    # 接口函数 + 接口出入参类型（按业务域拆文件）
    ├── router/
    │   ├── index.ts            # 静态路由 + 全局前置守卫
    │   └── permission.ts       # 动态路由（homeRouter）与按角色过滤
    ├── store/                  # Pinia：user.ts / permission.ts，index.ts 统一导出
    ├── utils/request/          # axios 二次封装（HYRequest 类）与请求配置
    ├── views/                  # 页面：login / register / home(布局) / trend / log / manage / test / common/404
    ├── components/             # 业务图表组件与全局公共组件
    └── common/styles/          # 全局 Less：变量、Element Plus / Idux 覆盖
```

## 4. 必须遵守的架构约定

### 4.1 路由与权限

- 静态路由只在 [src/router/index.ts](src/router/index.ts) 中注册；业务页面通过 [src/router/permission.ts](src/router/permission.ts) 的 `homeRouter` 动态添加。
- 页面访问权限由路由 `meta.role: number[]` 控制，当前角色存于 `localStorage.role`（字符串）。
- 菜单由 `router.getRoutes()` 中 `path` 含 `/home/` 且 `meta.isMenu === true` 的路由自动生成，`meta.title` / `meta.icon` 决定菜单文案与图标。新增菜单页必须同时补齐这两个字段。
- **新增页面 = 在 `homeRouter.children` 增加一条路由 + 在 `views/` 下建页面 + 按需设置 `meta`**，不要在 `router/index.ts` 里挂业务页面。

### 4.2 请求与接口

- 统一使用 [src/utils/request/index.ts](src/utils/request/index.ts) 导出的 `hyRequest`，禁止在组件里直接 `import axios`。
- 接口函数只放在 `src/api/*.ts`，一个业务域一个文件；出入参类型定义在同目录 [src/api/type.ts](src/api/type.ts) 或该文件内。
- 返回结构统一为 `ReturnDataType<T>`：`{ data, code, success, message }`，成功判定为 `code === '0'`（字符串）。
- 新接口默认带 `showLoading: false`（与现有接口保持一致），除非确实需要全局 loading。

### 4.3 状态管理

- 使用 Pinia，`defineStore` 的 `id` 全局唯一（现有：`main`、`permission`）。
- 需要持久化的字段显式写入 `localStorage`，并在 `clear()` 中一并清理。
- 组件内通过 `@/store` 或 `@/store/permission` 引入；不要在模块顶层调用 store（需在 `setup` 或函数内调用）。

### 4.4 Mock

- Mock 文件位于 `mock/`，为 **JS** 模块；`vite.config.ts` 中 `mockPath: 'mock'`、`supportTs: false`。
- 新增 Mock 后必须在 [mock/index.js](mock/index.js) 中 **被 import 并展开**，否则不会生效（当前 `mock/users`、`mock/log` 尚未接入，见 [docs/mock.md](docs/mock.md)）。
- Mock URL 统一以 `/mock` 开头，以匹配 `.env.development` 中的 `VITE_APP_BASE_URL=./mock`。

### 4.5 UI 与图表

- 默认使用 Idux（`Ix*` 组件），少量场景使用 Element Plus（`El*`）；两者均已全局注册，无需手写 import。
- 全局自定义组件在 [src/components/index.ts](src/components/index.ts) 注册（`IconSvg`、`SysTipInput`）；业务组件按域放在 `src/components/<域>/`，由页面显式 import。
- 图表：折线/柱状等通用图表用 ECharts，G2 语法图表用 `@antv/g2`。图表初始化必须处理 `resize`，并在 `onBeforeUnmount` 中移除监听、`dispose` 实例。
- **新增 ECharts 容器时必须使用唯一 DOM id（或 `ref`）**。现有部分组件硬编码了 `id`（如 `g2g-data-chart`），同一页面复用同一图表组件会导致 `getElementById` 取到错误节点。

### 4.6 样式

- 使用 Less，组件样式一律 `scoped`。
- `src/common/styles/variables.less` 由 Vite 自动注入到每个 Less 文件，可直接使用其中的变量（如 `@system-backgroud-color`），无需手动 `@import`。
- 全局覆盖只在 `src/common/styles/` 内进行，页面内不要写影响全局的选择器。

## 5. 编码规范

- 2 空格缩进；不加分号；字符串用单引号（ESLint `standard` 已强制）。
- 组件文件使用 PascalCase（如图表组件 `GoldenChartData.vue`），`views` 下页面统一为 `index.vue`。
- 优先 `<script setup lang="ts">`，`defineProps` / `defineEmits` 使用类型声明写法。
- 类型导入使用 `import type`；避免 `any`，确需时收敛在 API 边界。
- 不提交调试代码：`console.log` 会在生产构建中被 `drop_console` 移除，但源码中仍不应留下无意义日志（现有登录页、图表组件中已有历史调试日志，改动时可就近清理，不做无关重构）。
- 不做超出需求的“顺手优化”；保持改动最小、聚焦。

## 6. 改完代码的验证清单

1. `yarn lint` 无报错。
2. `yarn build` 类型检查通过（注意 `tsconfig` 开启了 `strict`）。
3. `yarn dev` 后手动走一遍受影响路径：
   - 未登录访问业务页 → 应跳转 `/login`
   - 登录后菜单是否按角色正确展示
   - 列表页分页、图表页数据是否正常渲染
4. 涉及接口的改动，同时确认 `mock/` 中对应 Mock 是否仍匹配（方法、URL、返回结构）。

## 7. 已知问题（改动相关代码时留意）

| 位置 | 问题 |
| --- | --- |
| [src/utils/request/index.ts](src/utils/request/index.ts) | 请求头 `token` 硬编码为 `'xxxxx'`，尚未接入真实 token |
| [src/utils/request/request.ts](src/utils/request/request.ts) | `showLoading` 的 ElLoading 逻辑被注释，开关当前无效 |
| [.env.production](.env.production) | `VITE_APP_BASE_URL` 为 `http://192.168.1.207`，缺少端口/结尾换行，部署前需确认 |
| [mock/index.js](mock/index.js) | 仅注册了 sign-in 与 chart 的 Mock，`users`、`log` 模块未引入 |
| `src/components/*Data/*ChartData.vue` | 图表容器使用固定 DOM id，组件复用会有冲突风险 |
| [src/views/login/index.vue](src/views/login/index.vue) | 注册跳转未启用，`onRegister` 中保留大量 `lodash` 调试输出 |

## 8. 文档索引

| 文档 | 内容 |
| --- | --- |
| [docs/README.md](docs/README.md) | 文档总览与阅读顺序 |
| [docs/architecture.md](docs/architecture.md) | 技术栈、启动链路、目录职责、构建与部署 |
| [docs/routing-and-permission.md](docs/routing-and-permission.md) | 路由表、登录流程、动态路由与角色权限、菜单生成 |
| [docs/state-management.md](docs/state-management.md) | Pinia store 设计与使用约定 |
| [docs/request-and-api.md](docs/request-and-api.md) | axios 封装、接口分层、环境变量与代理 |
| [docs/mock.md](docs/mock.md) | Mock 结构、注册方式、与真实后端切换 |
| [docs/ui-components-and-charts.md](docs/ui-components-and-charts.md) | Idux/Element Plus、自动注册、图标、Less、图表组件模式 |
