# 路由、登录与权限

涉及文件：

- [src/router/index.ts](../src/router/index.ts)：静态路由与全局守卫
- [src/router/permission.ts](../src/router/permission.ts)：动态路由 `homeRouter` 与 `initDynamicRoutes`
- [src/store/permission.ts](../src/store/permission.ts)：角色与动态路由状态
- [src/views/login/index.vue](../src/views/login/index.vue)：登录页
- [src/views/home/sliderMenu.vue](../src/views/home/sliderMenu.vue)：侧边菜单

## 1. 路由模式与静态路由

使用 Hash 模式（`createWebHashHistory`），访问形如 `/#/home/trend`。

静态路由只有 5 条：

| 路径 | 组件 | 说明 |
| --- | --- | --- |
| `/` | — | 重定向到 `/login` |
| `/login` | `views/login/index.vue` | 登录页 |
| `/register` | `views/register/index.vue` | 注册页（当前未从登录页跳转） |
| `/404` | `views/common/404.vue` | 404 页 |
| `/:pathMatch(.*)` | — | 兜底重定向到 `/404` |

**业务页面不在这里注册**，统一由动态路由注入。

## 2. 动态路由（角色过滤）

`homeRouter` 描述了 `/home` 布局及其子页面：

| 子路径 | 页面 | `meta.title` | `meta.role` | `meta.isMenu` |
| --- | --- | --- | --- | --- |
| `/home/trend` | `views/trend/index.vue` | 业务面板 | `[0, 1]` | `true` |
| `/home/log` | `views/log/index.vue` | 日志面板 | `[1]` | `true` |
| `/home/manage` | `views/manage/index.vue` | 用户面板 | `[1]` | `true` |
| `/home/test` | `views/test/index.vue` | — | `[0, 1]` | 未设置（不出现在菜单） |

`initDynamicRoutes(router)` 的行为：

1. 若 `permissionStore.hasDynamicRouter` 为 `true`，直接返回 `false`（避免重复添加）；
2. 从 `localStorage.role` 读取角色并 `parseInt`；
3. `cloneDeep(homeRouter)` 后按 `meta.role.includes(role)` 过滤子路由；
4. `router.addRoute` 注入，并置 `hasDynamicRouter = true`，返回 `true`。

注意：过滤只发生在 **子路由层级**，`/home` 布局本身始终会被添加；如果角色不在任何 `meta.role` 中，`/home` 会因没有子路由而显示空内容。

## 3. 全局守卫流程

```
beforeEach(to)
├─ to.path === '/login'                     → 放行
└─ 否则
   ├─ 无 localStorage.token                 → 跳转 /login
   └─ 有 token
      ├─ initDynamicRoutes() 返回 true      → next({ path: to.path, replace: true })（重新匹配新路由）
      ├─ to.path === '/404' 且存在 redirectedFrom → 回到 redirectedFrom.fullPath
      └─ 其余                               → 放行
```

关键点：

- 登录态判定只依赖 `localStorage.token` 是否存在，**不校验有效性**。
- 刷新页面后 Pinia 中的 `hasDynamicRouter` 会重置为 `false`，守卫会重新注入动态路由，因此刷新不会丢页面。
- 从 `redirectedFrom` 回跳是为了处理“动态路由尚未注入导致先命中 404”的场景。

## 4. 登录与登出

### 登录

```
表单校验（Idux Validators：passport 必填，password 6–18 位）
└─ loginAPI({ passport, password })            # POST /user/sign-in
   └─ res.code === '0' ?
      ├─ 否：直接 return（当前无错误提示）
      └─ 是：
         ├─ localStorage.setItem('token', res.data.token)
         ├─ permissionStore.setRole(String(res.data.user.role))
         ├─ initDynamicRoutes(router)
         └─ router.replace('/home')             # 由 /home 重定向到 /home/trend
```

### 登出

`views/home/header/index.vue` 调用 `permissionStore.clear()`：

- 清除 `localStorage` 中的 `role`、`rightList`、`token`
- 重置 `hasDynamicRouter = false`
- 然后 `router.replace('/login')`

注意：`clear()` 不会调用 `router.removeRoute` 移除已注入的动态路由，因此同一次会话内重新登录时，路由表可能仍保留上一个角色的页面。若需要严格隔离，可在 `clear()` 中记录并移除动态路由（当前未实现，改动前请确认影响范围）。

## 5. 菜单生成

`sliderMenu.vue` 不维护独立菜单配置，而是从路由表反推：

```
router.getRoutes()
  └─ filter(path 包含 '/home/')
     └─ filter(meta.isMenu === true)
        └─ map({ key: path, label: meta.title, icon: meta.icon })
```

选中态由当前 `route.path` 拆分得出，`router-link` 负责跳转。

因此 **菜单与路由是同一份数据源**：新增菜单页只需配置好路由 `meta`，菜单自动出现；反之，漏配 `title` 或 `isMenu` 会导致菜单缺失。

## 6. 新增一个受权限控制的页面

1. 新建 `src/views/<域>/index.vue`；
2. 在 `homeRouter.children` 中追加路由，补齐 `meta`：

```ts
{
  path: '/home/<域>',
  component: () => import('@/views/<域>/index.vue'),
  meta: {
    title: '页面标题',   // 菜单文案
    icon: 'desktop',     // Idux 图标名
    role: [0, 1],        // 可见角色
    isMenu: true         // 需要出现在菜单中
  }
}
```

3. 不要修改 `router/index.ts`，也不要手工往菜单里加项；
4. 验证：用对应角色登录 → 菜单出现 → 直接访问 `/#/home/<域>` 可正常渲染；换成无权限角色应看不到菜单。

图标名可在 [Idux 图标列表](https://idux.site/components/icon/) 中查询，`src/idux.ts` 已静态注册 `IDUX_ICON_DEPENDENCIES`，其余图标走 `/idux-icons/<name>.svg` 动态加载。
