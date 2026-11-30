# vue3app

基于 Vue 3 + TypeScript + Vite 的设备数据面板 Demo，包含登录/权限、动态路由菜单、列表分页与 ECharts 图表。

## 技术栈

Vue 3（`<script setup>`）、TypeScript、Vite 2、Vue Router 4（Hash 模式）、Pinia 2、Idux 1.2、Element Plus 2.2、ECharts 5、@antv/g2 4、Less、vite-plugin-mock。

## 快速开始

```bash
yarn install
yarn dev        # http://localhost:8000
yarn build      # vue-tsc 类型检查 + 构建
yarn lint       # ESLint 检查并自动修复
```

开发环境默认走本地 Mock（`.env.development` 中 `VITE_APP_BASE_URL=./mock`）。登录页可输入任意合法密码（6–18 位），Mock 返回角色 `1`。

## 目录结构

```
├── mock/            # 开发期 Mock 数据
├── nginx/           # 生产 Nginx 配置
├── src/
│   ├── api/         # 接口函数与类型
│   ├── router/      # 静态路由、守卫、动态路由
│   ├── store/       # Pinia store
│   ├── utils/request/  # axios 封装
│   ├── views/       # 页面
│   ├── components/  # 图表与公共组件
│   └── common/styles/  # 全局 Less
├── AGENTS.md        # AI 编码助手协作规范（开发前必读）
└── docs/            # 架构与开发文档
```

## 文档

| 文档 | 内容 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | 项目约定速查（AI 编码助手与开发者通用） |
| [docs/README.md](docs/README.md) | 文档总览与阅读顺序 |
| [docs/architecture.md](docs/architecture.md) | 技术栈、启动链路、目录职责、构建部署 |
| [docs/routing-and-permission.md](docs/routing-and-permission.md) | 路由、登录流程、角色权限、菜单生成 |
| [docs/state-management.md](docs/state-management.md) | Pinia store 设计与约定 |
| [docs/request-and-api.md](docs/request-and-api.md) | 请求封装、接口分层、环境变量 |
| [docs/mock.md](docs/mock.md) | Mock 结构、注册方式、后端切换 |
| [docs/ui-components-and-charts.md](docs/ui-components-and-charts.md) | UI 库、图标、样式、图表组件 |

## 部署

```bash
yarn build
docker build -t vue3app .
```

`Dockerfile` 基于 Nginx，将 `dist/` 拷贝到 `/var/www/webui`，监听 80 端口；`nginx/cloud.conf` 为站点配置。

## 推荐 IDE 配置

- [VS Code](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar)

### 为 `.vue` 导入提供类型支持

TypeScript 默认无法推断 `.vue` 文件的类型，需要 Volar 的 Take Over 模式：

1. 命令面板执行 `Extensions: Show Built-in Extensions`，找到 `TypeScript and JavaScript Language Features`，右键选择 `Disable (Workspace)`；
2. 执行 `Developer: Reload Window` 重载窗口。

更多说明见 [Volar Take Over 文档](https://github.com/johnsoncodehk/volar/discussions/471)。
