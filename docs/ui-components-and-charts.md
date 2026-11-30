# UI 组件、图标与图表

## 1. UI 库

项目同时使用两套 UI 库，职责划分如下：

| 库 | 使用方式 | 典型用法 |
| --- | --- | --- |
| Idux（`Ix*`） | 在 [src/idux.ts](../src/idux.ts) 中全量注册 | 布局、菜单、表格、表单、按钮、图标 |
| Element Plus（`El*`） | `unplugin-vue-components` + `ElementPlusResolver` 按需自动引入 | `ElInput`、`ElTooltip`（见 `SysTipInput`） |

新增 UI 时**优先使用 Idux**，与现有页面保持一致；Element Plus 仅用于 Idux 缺失的组件或已有封装。

### Idux 注册（src/idux.ts）

- `app.use(IduxCdk).use(IduxComponents).use(IduxPro).use(globalConfig)`
- 图标：`addIconDefinitions(IDUX_ICON_DEPENDENCIES)` 静态注册内置依赖图标；其余图标通过 `loadIconDynamically` 从 `/idux-icons/<name>.svg` 拉取（不会打进 bundle，也不会随构建自动生成，缺失时需自行把 svg 放入 `public/idux-icons/`）。
- 默认语言为中文，`locale` 注释保留可切换英文。
- 同时引入了 `@idux/components/default.less` 与 `@idux/pro/default.less`。

### 自动引入

- `AutoImport` / `Components` 的 resolver 已配置 `ElementPlusResolver` 与 `IconsResolver`。
- `components.d.ts` 与 `auto-imports.d.ts` 为插件生成文件，**不要手工编辑**；新增组件后由 dev server 自动更新，建议提交。
- 由于 Idux 是 `app.use` 全量注册，`Ix*` 组件不需要 import，也不会出现在 `components.d.ts` 中。

## 2. 全局公共组件

[src/components/index.ts](../src/components/index.ts) 以插件形式注册了两个全局组件：

| 组件 | 路径 | 说明 |
| --- | --- | --- |
| `IconSvg` | `components/common/IconSvg/index.vue` | 使用 SVG Sprite，`name` 对应 `src/assets/icon-svg/<name>.svg`，`color`/`size` 可选 |
| `SysTipInput` | `components/common/SysTipInput/index.vue` | Element Plus `ElInput` + `ElTooltip` 封装，支持 `v-model` |

### SVG 图标

- 图标文件放在 `src/assets/icon-svg/`，`vite-plugin-svg-icons` 以 `symbolId: icon-[name]` 生成雪碧图；
- 使用方式：`<IconSvg name="add-circle" />`（新增 svg 后文件名即 `name`）；
- Sprite 注册依赖 `main.ts` 中的 `import 'virtual:svg-icons-register'`，不要移除。

Idux 图标与 SVG 图标是两套体系：`IxIcon` 用 Idux 图标名（如 `user`、`eye`），`IconSvg` 用本地 svg 文件名。

## 3. 样式组织

| 文件 | 作用 |
| --- | --- |
| `src/common/styles/variables.less` | 全局 Less 变量，由 Vite 自动注入每个 Less 文件 |
| `src/common/styles/index.less` | 全局样式入口，引入 `element-ui/input.less` 与 `idux.less` |
| `src/common/styles/element-ui/input.less` | Element Plus 组件覆盖 |
| `src/common/styles/idux.less` | Idux 菜单行高等覆盖 |

`vite.config.ts` 中：

```ts
css: {
  preprocessorOptions: {
    less: { javascriptEnabled: true, additionalData: '@import "@/common/styles/variables.less";' }
  }
}
```

因此在任意 `.vue` 的 `<style lang="less">` 中可以直接使用 `@system-backgroud-color` 等变量，**不要再手动 import 变量文件**（会重复注入）。

约定：

- 组件样式一律 `scoped`；
- 第三方组件覆盖统一放 `src/common/styles/`，不要在页面里写 `.ix-*` / `.el-*` 全局选择器；
- 现有页面存在较多行内 `style`（如 `style="background-color: rgb(42, 42, 42)"`），新代码优先用 class + Less。

## 4. 图表

### 4.1 ECharts（主要）

现有多数组件采用同一模式（如 `GoldenChartData.vue`、`g2gChartData.vue`、`oocChartData.vue`、`oerCharData.vue`）：

```
onMounted
  └─ document.getElementById('<固定 id>')
     └─ init(el) → setOption(option)
watchEffect(props.chartData)
  └─ chart.setOption({ series, yAxis })
window resize → chart.resize()
onBeforeUnmount → removeEventListener
```

约定与改进点：

- ✅ 图表组件只接收 `chartData` props，取数在页面完成（`views/trend/index.vue` 中统一请求四个接口）。
- ✅ 必须处理 `resize`，并在 `onBeforeUnmount` 中移除监听。
- ⚠️ 当前使用**固定 DOM id**（`golden-data-chart`、`g2g-data-chart`、`ooc-data-chart` 等）。同一页面复用同一个图表组件时 `getElementById` 会取到第一个节点，导致图表渲染到错误位置或空白。**新组件请使用 `ref` + `init(ref.value)`，或为容器生成唯一 id**。
- ⚠️ 切换页面时没有调用 `chart.dispose()`，频繁切换可能造成内存泄漏；新增/修改图表组件时建议补上。
- ECharts 通过 `import { EChartsOption, init } from 'echarts'` 全量引入；如需减包可改为 `echarts/core` 按需注册，但这属于全局改动，需评估影响。

### 4.2 @antv/g2

`src/components/antvData/antvChartData.vue` 是一个 G2 v4 语法示例（`new G2.Chart` → `chart.data()` → `chart.line().position()` → `chart.render()`），当前**未被任何页面引用**。

如需正式使用 G2：

1. 容器同样使用 `ref`，避免 id 冲突；
2. `onBeforeUnmount` 中调用 `chart.destroy()`；
3. 在 `package.json` 中保留 `@antv/g2` 依赖即可，无需额外注册插件。

### 4.3 新增图表组件清单

1. 在 `src/components/<域>/` 下新建 `XxxChartData.vue`，只接收 `chartData` 等展示型 props；
2. 容器使用唯一 id 或 `ref`，初始化后处理 `resize` 与销毁；
3. 页面中请求数据后传给组件；
4. 若需要在多个页面复用，确认容器标识不会冲突。

## 5. 表格与表单

- 表格使用 Idux `IxTable`，分页逻辑集中在 `views/log/index.vue`、`views/manage/index.vue` 的 `setPagination`：修改 `pageSize` 时把 `pageIndex` 重置为 1。
- 分页 `total` 目前直接取 `data.length`（Mock 返回全量数据），接入真实分页接口后需改为响应中的总数字段。
- 表单使用 Idux `@idux/cdk/forms` 的 `useFormGroup` + `Validators`（见登录页），提交前判断 `formGroup.valid.value`，否则 `markAsDirty()`。
- 消息提示：`ElMessage` 已通过 ESLint `globals` 声明为全局只读，可直接调用，无需 import（但为了类型提示，新代码显式 `import { ElMessage } from 'element-plus'` 更稳妥，参考 `views/login/index-el.vue`）。
