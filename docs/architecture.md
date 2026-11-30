# 架构说明

## 1. 技术栈

| 分类 | 选型 | 说明 |
| --- | --- | --- |
| 框架 | Vue 3.2 | 全部使用 `<script setup>` 单文件组件 |
| 语言 | TypeScript 4.5 | `tsconfig` 开启 `strict`、`isolatedModules`；`@/*` 映射到 `src/*` |
| 构建 | Vite 2.9 | 双 HTML 入口、`@vitejs/plugin-vue`、`@vitejs/plugin-vue-jsx` |
| 路由 | Vue Router 4 | `createWebHashHistory`（Hash 模式） |
| 状态 | Pinia 2 | 同时保留了 `vuex` 依赖，但代码中未使用 |
| UI | Idux 1.2 | 主 UI 库，全量注册（`src/idux.ts`） |
| UI | Element Plus 2.2 | 少量组件（如 `ElInput`、`ElTooltip`），按需自动引入 |
| 图表 | ECharts 5.4 / @antv/g2 4.2 | ECharts 为主，G2 用于探索性示例 |
| 样式 | Less | 变量自动注入，组件样式 `scoped` |
| Mock | vite-plugin-mock + mockjs | 仅开发期启用，`mock/` 目录 |
| 质量 | ESLint（standard + vue3-strongly-recommended） | 开发期 `vite-plugin-eslint` 实时校验 |

## 2. 应用启动链路

```
index.html (含 <!-- __INDEX__ --> 占位)
  └─ /src/main.ts
       ├─ createApp(App)
       ├─ createPinia()            # 状态容器
       ├─ app.use(Idux)            # Idux + 图标定义（src/idux.ts）
       ├─ app.use(router)          # 路由 + 全局守卫
       ├─ app.use(commonComponents)# 全局注册 IconSvg / SysTipInput
       └─ import 'virtual:svg-icons-register' + 全局 Less
```

`vite.config.ts` 中自定义插件 `demo-transform` 会把 `index.html` 里的 `<!-- __INDEX__ -->` 替换为 `<base href="...">`：

- 生产环境：`//cloudstatic.sundray.com.cn`
- 其他环境：`//cloud.sundray.com.cn`

因此 **静态资源与后端资源的相对路径都依赖这个 base**，改动入口 HTML 时不要删除该占位注释。

## 3. 目录职责

| 目录/文件 | 职责 | 修改注意 |
| --- | --- | --- |
| `src/main.ts` | 应用装配 | 新增全局插件时在此注册，注意顺序 |
| `src/App.vue` | 根组件，只放 `<router-view />` | 不要在此堆业务逻辑 |
| `src/idux.ts` | Idux 全量注册、图标加载 | 图标缺失时优先检查此处 |
| `src/router/` | 静态路由、守卫、动态路由 | 见 [routing-and-permission.md](routing-and-permission.md) |
| `src/store/` | Pinia store | 见 [state-management.md](state-management.md) |
| `src/api/` | 接口函数与类型 | 见 [request-and-api.md](request-and-api.md) |
| `src/utils/request/` | axios 封装 | 全局行为（token、错误处理）改这里 |
| `src/views/` | 页面级组件 | 业务页面放 `views/<域>/index.vue` |
| `src/components/` | 业务图表组件 + 公共组件 | 公共组件需在 `components/index.ts` 注册 |
| `src/common/styles/` | 全局样式与 Less 变量 | 变量文件由 Vite 自动注入 |
| `mock/` | 开发期 Mock | 见 [mock.md](mock.md) |
| `nginx/` + `Dockerfile` | 静态部署 | 产物目录 `/var/www/webui`，监听 80 |

## 4. 页面与组件分层

```
views/                页面（组合业务逻辑、发请求、持有页面状态）
  └─ components/      展示型/图表型组件（通过 props 接收数据）
        └─ common/    与业务无关的通用组件（全局注册）
```

约定：

- 页面负责“取数 + 编排”，图表组件只负责“渲染”。
- 图表组件通过 `defineProps<{ chartData: T[] }>()` 接收数据，如 `src/components/goldenData/GoldenChartData.vue`。
- 跨页面复用的组件才放入 `src/components/common/` 并全局注册，其余保持局部引入。

## 5. 构建、环境与部署

### 5.1 环境变量

| 文件 | 变量 | 值 |
| --- | --- | --- |
| `.env.development` | `VITE_APP_BASE_URL` | `./mock` |
| `.env.production` | `VITE_APP_BASE_URL` | `http://192.168.1.207` |

由 `src/utils/request/config.ts` 读取，作为 axios 的 `baseURL`。开发期 `./mock` 与 Mock 的 `/mock` 前缀配合，使请求落到本地 Mock。

### 5.2 多入口构建

`vite.config.ts` 的 `build.rollupOptions.input` 声明了两个入口：

- `index.html` → `main`
- `i-index.html` → `imain`

新增/删除入口时需同步修改此处，否则产物缺失。

### 5.3 构建与部署

```bash
yarn build      # vue-tsc --noEmit && vite build，输出 dist/
docker build -t vue3app .   # Dockerfile：nginx + 拷贝 dist 到 /var/www/webui
```

生产构建开启了 `terser`，并 `drop_console` / `drop_debugger`；`base: './'` 表示使用相对路径，便于挂载在子路径下。

### 5.4 开发代理

`server.proxy` 仅配置了 `/api` → `http://127.0.0.1:8888` 并去掉 `/api` 前缀。当前 `baseURL` 并未使用 `/api`，即 **代理配置处于预留状态**；若改为直连真实后端，可把 `VITE_APP_BASE_URL` 设为 `/api` 并启用该代理。
