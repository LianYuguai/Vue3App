# Mock 数据

## 1. 工作原理

开发期通过 `vite-plugin-mock` 在 Vite dev server 上挂载 Mock 中间件，配置见 [vite.config.ts](../vite.config.ts)：

```ts
viteMockServe({
  mockPath: 'mock',      // 根目录 mock/ 下扫描
  localEnabled: true,    // 开发环境启用
  prodEnabled: false,    // 生产环境不打包 Mock
  supportTs: false,      // 只读取 .js，不支持 .ts
  watchFiles: true       // 文件变更自动生效
})
```

请求之所以能命中 Mock，是因为两层前缀的拼接：

```
.env.development: VITE_APP_BASE_URL = './mock'
api 中的 url:      '/user/sign-in'
最终请求:          ./mock/user/sign-in
Mock 注册的 url:   /mock/user/sign-in
```

浏览器会把相对路径 `./mock/user/sign-in` 解析为 `/mock/user/sign-in`，从而与 Mock 的注册路径一致。

## 2. 目录与当前注册情况

```
mock/
├── index.js          # 汇总出口（vite-plugin-mock 实际读取的入口）
├── chart/index.js    # /mock/goldencham-data、/mock/g2g、/mock/oer、/mock/ooc
├── log/index.js      # /mock/log/list
└── users/index.js    # /mock/user/list
```

`mock/index.js` 目前的内容：

```js
import chartMock from './chart'
export default [
  { url: '/mock/user/sign-in', method: 'post', response: ... },
  ...chartMock
]
```

**注意**：`mock/log/index.js` 与 `mock/users/index.js` 没有被 `mock/index.js` 引入，因此 `/mock/log/list`、`/mock/user/list` 当前不会返回 Mock 数据。日志面板与用户面板要跑通数据，需先在 `mock/index.js` 中注册这两个模块：

```js
import chartMock from './chart'
import logMock from './log'
import usersMock from './users'

export default [
  // ...sign-in
  ...chartMock,
  ...logMock,
  ...usersMock
]
```

## 3. Mock 条目格式

每个条目至少包含 `url`、`method`、`response`：

```js
export default [
  {
    url: '/mock/log/list',
    method: 'get',
    response: ({ query }) => {
      return {
        code: '0',
        success: true,
        data: []
      }
    }
  }
]
```

- `response` 接收请求上下文（可解构 `query`、`body`、`headers` 等），返回值即响应体。
- 返回结构必须与 [src/api/type.ts](../src/api/type.ts) 的 `ReturnDataType` 一致：`{ code: '0', success: true, data, message? }`。
- 响应会经过 `mockjs` 的 `Mock.mock()` 处理（插件内部行为），因此可以使用 `mockjs` 的模板语法；当前 Mock 均为静态数据，未使用随机模板。
- `method` 不区分大小写（插件内部转大写后比较），但仍请与接口函数的 HTTP 方法保持一致（登录是 `post`，其余为 `get`）。

## 4. 新增 Mock 的步骤

1. 在 `mock/<域>/index.js` 中 `export default []` 并添加条目；
2. 在 `mock/index.js` 中 `import` 后展开；
3. 确认 `src/api/<域>.ts` 的 `url` 在去掉 `VITE_APP_BASE_URL` 前缀后与 Mock 的 `url` 一致；
4. `yarn dev` 后请求对应页面，浏览器 Network 中应看到请求由 dev server 直接返回（无代理转发）。

`watchFiles: true` 下修改 Mock 文件会自动生效，无需重启；若新增了**文件**（而非修改已有文件），建议重启 dev server 以确保被扫描到。

## 5. 与真实后端切换

| 场景 | 做法 |
| --- | --- |
| 联调真实后端 | 修改 `.env.development` 的 `VITE_APP_BASE_URL` 为后端地址（如 `http://127.0.0.1:8888`），Mock 请求不再命中 |
| 走本地代理 | 把 `VITE_APP_BASE_URL` 设为 `/api`，由 `server.proxy` 转发到 `http://127.0.0.1:8888` 并去掉 `/api` 前缀 |
| 生产环境 | `prodEnabled: false`，Mock 不会进入产物；确保 `.env.production` 的地址正确 |

切换后需同步检查 Mock 与真实接口在**字段名、`code` 取值、分页字段名**（`page` / `pageSize`）上是否一致，否则页面会出现空数据却无报错的情况。
