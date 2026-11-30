# 请求封装与接口分层

## 1. 分层结构

```
views / components        页面调用 getXxxAPI()
        │
src/api/*.ts              接口函数 + 出入参类型
        │
src/utils/request/index.ts  hyRequest 实例（baseURL / timeout / 业务拦截器）
        │
src/utils/request/request.ts  HYRequest 类（axios 实例 + 通用拦截器 + 泛型方法）
        │
src/utils/request/config.ts   BASE_URL / TIME_OUT
```

规则：**页面与组件不允许直接 `import axios`**，一律通过 `src/api` 暴露的函数获取数据。

## 2. 配置

[src/utils/request/config.ts](../src/utils/request/config.ts)：

| 配置 | 值 |
| --- | --- |
| `BASE_URL` | `import.meta.env.VITE_APP_BASE_URL` |
| `TIME_OUT` | `10000` ms |

| 环境 | `VITE_APP_BASE_URL` | 实际请求示例 |
| --- | --- | --- |
| development | `./mock` | `./mock/user/sign-in` → 命中本地 Mock |
| production | `http://192.168.1.207` | `http://192.168.1.207/user/sign-in` |

`vite.config.ts` 中 `/api` → `http://127.0.0.1:8888` 的代理当前未被使用（`BASE_URL` 不包含 `/api`），属于预留配置。

## 3. `HYRequest` 类

定义在 [src/utils/request/request.ts](../src/utils/request/request.ts)，要点：

- 构造时创建 axios 实例，并依次注册 **实例级拦截器**（来自 `config.interceptors`）和 **通用拦截器**。
- 通用响应拦截器直接返回 `res.data`，因此上层拿到的就是业务响应体，不再有 `AxiosResponse` 包装。
- 提供泛型方法：

```ts
request<T>(config: HYRequestConfig<T>): Promise<T>
get<T>(config: HYRequestConfig<T>): Promise<T>
post<T>(config: HYRequestConfig<T>): Promise<T>
delete<T>(config: HYRequestConfig<T>): Promise<T>
patch<T>(config: HYRequestConfig<T>): Promise<T>
```

- 支持单次请求的 `interceptors` 覆盖与 `showLoading` 开关。
- 方法统一接收 **一个 config 对象**（`{ url, params, data, ... }`），不接收位置参数。

自定义配置类型见 [src/utils/request/type.ts](../src/utils/request/type.ts)：`HYRequestConfig` 在 `AxiosRequestConfig` 基础上扩展了 `interceptors`、`showLoading`。

## 4. `hyRequest` 实例

[src/utils/request/index.ts](../src/utils/request/index.ts) 创建全局唯一实例：

- 请求拦截器：向 headers 注入 `token` —— **当前为硬编码 `'xxxxx'`**，接入真实登录态时应改为读取 `localStorage.token`。
- 响应错误拦截器：仅打印日志并返回错误对象，没有统一的提示或登出逻辑。
- 导出默认实例 `hyRequest`。

扩展全局行为（统一鉴权、错误提示、401 跳转）优先改这里，而不是散落到各接口函数。

## 5. 接口函数写法

以 [src/api/user.ts](../src/api/user.ts) 为例：

```ts
import hyRequest from '@/utils/request'
import { UserLoginParam, ReturnDataType, UserLoginRes } from './type'

export function loginAPI (params: UserLoginParam) {
  return hyRequest.post<ReturnDataType<UserLoginRes>>({
    url: '/user/sign-in',
    showLoading: false,
    params
  })
}
```

约定：

| 约定 | 说明 |
| --- | --- |
| 命名 | 动作用 `get / login / ...` + 业务名 + `API`，如 `getLogListAPI` |
| 文件 | 一个业务域一个文件（`user.ts`、`log.ts`、`g2g.ts`、`oer.ts`、`ooc.ts` 等） |
| 泛型 | `hyRequest.<method><ReturnDataType<T>>`，`T` 为 `data` 的类型 |
| `showLoading` | 现有接口统一传 `false`，保持默认关闭 |
| `params` vs `data` | `params` 拼到 query string，`data` 才是请求体。现有 POST 接口继续使用 `params`（服务端按 query 接收），新增接口请按后端约定选择 |

## 6. 响应结构与成功判定

[src/api/type.ts](../src/api/type.ts)：

```ts
export interface ReturnDataType<T = any> {
  data: T
  code: string
  success: boolean
  message: string
}
```

- 成功判定为 `code === '0'`（字符串，不是数字 `0`，也不是 HTTP 状态码）。
- Mock 返回的 `code` 也是 `'0'`，与真实接口保持一致。
- 现有页面普遍**未处理失败分支**（如登录时 `if (res.code !== '0') return`，无提示）；新增功能如需错误提示，使用 `ElMessage`（ESLint 已将 `ElMessage` 声明为全局只读，可直接使用）。

## 7. 已知问题

| 位置 | 问题 | 影响 |
| --- | --- | --- |
| `utils/request/index.ts` | `token` 硬编码 `'xxxxx'` | 真实鉴权不可用 |
| `utils/request/request.ts` | 响应错误拦截器 `return err` 而非 `Promise.reject(err)` | 请求失败时 Promise 可能被 resolve，调用方 `try/catch` 失效；且直接访问 `err.response.status`，网络错误（无 response）会抛异常 |
| `utils/request/request.ts` | `showLoading` 的 ElLoading 实现被注释 | 该开关当前无效果 |
| `utils/request/request.ts` | 多处 `console.log` | 生产构建会被移除，但源码噪音较大 |
| `.env.production` | `VITE_APP_BASE_URL` 缺少端口且文件无结尾换行 | 部署前需与后端确认 |

修改上述逻辑属于**全局行为变更**，需在 PR 描述中说明影响范围，并回归登录、列表、图表三类请求。

## 8. 新增一个接口（清单）

1. 在 `src/api/type.ts`（或对应业务文件）补充入参/出参类型；
2. 在 `src/api/<域>.ts` 增加 `getXxxAPI` 函数，使用 `hyRequest` 与 `ReturnDataType<T>`；
3. 在 `mock/` 增加同 URL、同 method 的 Mock，并在 `mock/index.js` 注册（见 [mock.md](mock.md)）；
4. 页面中 `const { data } = await getXxxAPI(params)`，并处理 `code !== '0'` 的分支。
