# 状态管理（Pinia）

## 1. 初始化

`src/main.ts` 中创建并挂载：

```ts
const app = createApp(App)
const pinia = createPinia()
app.use(pinia)
```

`src/store/index.ts` 统一转出所有 store：

```ts
export * from './user'
export * from './permission'
```

组件中可按 `@/store`（聚合出口）或 `@/store/permission`（具体模块）引入，两种写法在现有代码中并存，新代码建议从聚合出口引入。

未使用 `pinia-plugin-persistedstate`，需要持久化的字段由 action 手动写入 `localStorage`。

## 2. Store 清单

### 2.1 `usePermissionStore`（id: `permission`）

权限与登录态的核心 store，定义在 [src/store/permission.ts](../src/store/permission.ts)。

| 字段 | 类型 | 来源 | 说明 |
| --- | --- | --- | --- |
| `role` | `string \| null` | `localStorage.getItem('role')` | 当前角色，登录成功后写入 |
| `rightList` | `string` | `localStorage.getItem('rightList') \|\| '[]'` | 预留的权限列表，当前未被业务使用 |
| `hasDynamicRouter` | `boolean` | `false` | 动态路由是否已注入，仅在内存中，刷新后重置 |

| Getter / Action | 行为 |
| --- | --- |
| `getRole` | 返回 `role` 或 `''` |
| `getRightList` | 返回 `rightList` 或 `''` |
| `setRole(data: string)` | 同步更新 state 与 `localStorage.role` |
| `setRightList(data)` | 同步更新 state 与 `localStorage.rightList` |
| `setHasDynamicRouter(data: boolean)` | 仅更新内存状态 |
| `clear()` | 删除 `rightList`、`role`、`token`，并重置 `hasDynamicRouter` |

使用位置：

- 登录成功：`setRole(String(res.data.user.role))`（`views/login/index.vue`、`views/login/index-el.vue`）
- 路由守卫：`initDynamicRoutes` 内读取 `getRole`、调用 `setHasDynamicRouter`（`router/permission.ts`）
- 退出登录：`views/home/header/index.vue` 调用 `clear()`

为方便在非组件模块（如路由守卫）中使用，额外导出了 `usePermissionStoreOut()`，它内部调用 `usePermissionStore()` 并返回实例。

### 2.2 `useStore`（id: `main`）

定义在 [src/store/user.ts](../src/store/user.ts)，目前是模板残留：

- state：`name`、`age`、`sex`
- getter：`getUserName`
- action：`getUserInfoAPI`（仅 `console.log`，未接接口）

该 store 未被任何页面使用。注意同一文件中的 `useStoreOut()` 返回的是 **store 函数本身**（`return useStore`），而 `permission.ts` 中是 `return usePermissionStore()`（返回实例），两者签名不一致。若后续启用用户信息 store，应统一为返回实例的写法。

## 3. 使用约定

1. **在 `setup` 或函数体内调用 store**，不要在模块顶层调用，否则可能在 Pinia 安装前执行。
2. `defineStore` 的 `id` 必须全局唯一，新增 store 前先检查现有 id（`main`、`permission`）。
3. 需要跨刷新保留的数据显式写入 `localStorage`；如果同时要在 `clear()` 中清理，请一并补充。
4. 登录态目前以 `localStorage.token` 为唯一判据（见 `router/index.ts` 守卫），新增登录相关逻辑时不要引入第二套 token 存储位置。
5. 避免在 store 中直接调用 `router`；路由相关编排（如 `initDynamicRoutes`）放在调用方或 `router/` 目录中。

## 4. 新增一个 store

```ts
// src/store/<domain>.ts
import { defineStore } from 'pinia'

export const useDomainStore = defineStore('domain', {
  state: () => ({
    list: [] as string[]
  }),
  getters: {
    getList (state) {
      return state.list
    }
  },
  actions: {
    setList (list: string[]) {
      this.list = list
    }
  }
})
```

然后在 `src/store/index.ts` 中 `export * from './<domain>'`，页面里 `const store = useDomainStore()` 即可。
