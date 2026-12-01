# 009 桌面版插件接口协议(Win11)

> 状态:本仓库移植时的对照参考,不是 DSH 的规范文本。核对对象为 `@deepseek-ai/dsh-*` **0.2.2-rc.5**(npm 上 `next` tag),规则来自 DSH 官方文档、`dsh-app-boot` 的插件元信息读取实现,以及若干已在 Windows 上跑通的插件包。字段名与代码形态按原样保留英文。

## 桌面端没有自己的插件协议

这一点决定了移植范围,先说清:

- DeepSeek Harness 的桌面体验**不是一个独立的客户端**,而是 Web profile 的同一份 GUI 渲染在 Chromium 应用窗口里(Electron 的 `BrowserWindow`,或 Chromium `--app` 模式)。桌面壳做的事情是 `dsh web --port 0` 起同一个 host,再把窗口指向它。
- 因此 host 插件照常在 dsh 进程内运行,客户端插件(`dsh.client`)照常经启动脚本图加载 —— 与在浏览器里打开 `127.0.0.1:3080` 完全一致。
- **为 Win11 桌面写插件,就是写一个 Web profile 插件。** 与 Linux/macOS 的差异只在两处:平台门控(`process.platform`)与路径约定(`C:\`、`%USERPROFILE%`)。

后文所有内容同时适用于桌面窗口与浏览器页面;标注「桌面」处指桌面壳额外读取的部分。

## 两份 manifest

两者都写在 `package.json` 的 `dsh` 键下,回答的问题不同,没有任何包同时是两者。

| 概念 | 字段 | 是什么 | 谁写 |
| --- | --- | --- | --- |
| 组合包 bundle | `dsh.bundle` | 附带一个配置层的 npm 包,回答「这个包贡献什么」:一份 patch 文件 | 插件作者 |
| profile | `dsh.profile` | `$DSH_HOME/profiles/<name>` 下的目录,回答「哪些组合包按什么顺序组成」 | `dsh plugin` 维护,不手写 |

## package.json 字段清单

以本仓库为例(`dsh-superagent`),逐项都是协议要求:

| 字段 | 必需 | 规则 |
| --- | --- | --- |
| `name` | 是 | 同时是客户端 artifact 的 `id`,两者必须一致 |
| `type: "module"` | 建议 | host 入口按 ESM 加载 |
| `main` | 是 | host 侧 Cordis 插件入口 |
| `exports["."]` | 是 | 指向 host 入口,`types` 与 `default` 各一份 |
| `exports["./client"]` | 有客户端半边时 | 必须是字符串或 `{ default: string }`,指向浏览器 artifact |
| `exports["./package.json"]` | 是 | 不暴露它,宿主读不到 `icon` 与 `name`,插件卡片会退化成纯包名 |
| `exports["./locale/*.json"]` | 用 locale 时 | 同上,漏掉则标题描述不生效 |
| `exports["./icon"]` | 可选 | 与顶层 `icon` 字段二选一,顶层优先 |
| `files` | 是 | npm 白名单。漏掉 `client.js`、`icon.svg`、`locale/`、`cordis.patch.yml` 中任何一项,界面静默降级 |
| `dsh.bundle.patch` | 是 | patch 文件路径,字符串或按序应用的文件数组 |
| `dsh.client.platform` | 有客户端半边时 | 必须是 `"web"`,桌面窗口同样用 `web` |
| `dsh.client.inject` | 否 | 只排序激活顺序,**不会**替你 import 任何模块 |
| `dsh.client.immediately` | 否 | `true` 表示开机即加载;面板类等插槽按需加载的省略 |
| `dsh.client.external` | 否 | 声明非 baseline 的运行时依赖,见模块请求表 |
| `icon` | 可选 | 包内相对路径,见下文图标规则 |
| `engines.dsh` | 是 | 支持的 DSH 版本范围,例如 `^0.2.2-rc.5`;不满足则安装与启动均被拒 |
| `peerDependencies` | 是 | 与宿主共享实例的 `@deepseek-ai/dsh-*` 全部列出 |
| `devDependencies` | 是 | 同一批包再声明一次,供类型检查与独立测试 |

`peerDependencies` 与 `devDependencies` 的双重声明不是洁癖:运行时的解析按 peer 声明取安装中的那一份,devDependency 副本只给你自己的 `tsc` 和 `vitest` 用。第三方独立依赖放 `dependencies`。

## 客户端半边:artifact 格式

浏览器 artifact **不是 ES module**,是懒加载的工厂注册。宿主从安装包原样提供到 `/plugins`,启动时合成 boot 脚本:

```js
window.__ModuleLoader__.load({
  id: 'dsh-superagent',            // 等于 package.json 的 name,不一致则组合失败
  factory(require) {
    const React = require('react')
    return {
      inject: ['slots'],
      apply(ctx) {
        ctx.slots.inject('sidebar.panellist', () => ctx.slots.register(
          { name: 'sidebar.panellist', id: 'superagent', order: 50 },
          Panel,
        ))
      },
    }
  },
})
```

硬性规则:

| 规则 | 说明 |
| --- | --- |
| `id` 等于包名 | 宿主按 manifest 的包名识别浏览器模块,不匹配直接组合失败 |
| 执行该文件只注册工厂 | 模块副作用必须放进 `apply`;插槽卸载时资源必须被回收 |
| React 用共享副本 | `require('react')` 解析到宿主那份。不要装第二个 React、不要 CDN、不要 UMD |
| 工厂自包含 | 支持编译器生成的包内 chunk 走 `import()`;手写相对 import 不是受支持的模块边界 |
| 编译产物保持形状 | 编译客户端半边时,输出必须是同样的 loader-factory 形状 |

### 模块请求表

宿主预置一张冻结的 baseline 表,表外的请求必须声明,否则组合期直接拒绝:

| 请求 | 处理 |
| --- | --- |
| `react`、`react/jsx-runtime` | baseline,无需声明 |
| 另一个已启用插件的包行 | 仅在模块系统能解析到它时,写进 `dsh.client.external` |
| 任意 npm 库 | 打进 `client.js`,不要指望浏览器去取 |
| `@deepseek-ai/dsh-client-ui-*` 等宿主客户端包 | **不是扩展点**,不要 import;一次失败的 `require` 会让整个插槽条目空白 |

组合期会拒绝:畸形请求、缺失的供应者、自请求、同步环。纯类型的 import 会被擦除,不产生请求。

### 插槽注册

```js
ctx.slots.inject('<slot 名>', () => ctx.slots.register({ name: '<slot 名>', id, order }, Component))
```

- 选一个**已经分配了空间**的插槽。装饰性内容用 `conversation.composer.dock`;整页用 page 类插槽。
- `inject` 回调在宿主声明的插槽收起并返回时会被重新求值,所以要把每个注册都从回调里返回,卸载才会发生。
- 插槽的 props 与 options 以运行中的 host 为准,不要照抄别的插件。已知的一处不对称:`sidebar.panellist` 用 `id`,`main` 用 `key`,写错就不显示。
- 不要读别的插件的 DOM、样式表或组件内部。

### 样式与文案

- 颜色与圆角只用宿主 token:`--dsw-alias-*`、`--dsw-radius-*`。字面色值只用于美术资源。
- 不要在组件外渲染、不要往 `document.body` 追加、不要替换应用根节点;不要把 host 的 HTML 页面塞进 iframe —— 会丢主题 token、明暗切换与语言。
- 所有用户可见文案走 locale 服务,不要硬编码英文。

## patch 层语义

`cordis.patch.yml` 是**顶层 YAML 数组**,一个条目只有两种操作:

| 操作 | 写法 | 行为 |
| --- | --- | --- |
| 插入 | `- insert:` 下挂子列表 | 按 `id` 追加一到多行 |
| 覆盖 | 不带 `insert`,用 `id` 定位 | 改 `name`/`config`/`disabled`/`inject`/`group`/`isolate`/`intercept` |

三个易踩的约束:

1. **`config` 是整值替换,不是深合并。** 覆盖别人的行时必须重述该行需要的每个键,只写改动的那一个会把其余键抹成 schema 默认值。
2. **`name` 必须能从目标 profile 的模块解析路径 import 到**,所以按包名引用,不写相对路径。
3. **失败只 warn。** `name` 与目标行不符、`id` 找不到目标行,loader 只告警并跳过该条,不会让启动失败。没有 `replace`、`ignore` 这类动词。

生效层序,后者按行胜出:

```
profile 的 dsh.profile.bundles(bundle patch 按列表顺序,base 在前)
  → profile 自己的 cordis.patch.yml
  → $DSH_HOME/cordis.patch.yml(机器级,跨 profile)
  → 每个 --patch <path> overlay(按 argv 顺序)
```

所有层被拍平成一份列表一次性应用,根 `cordis.yml` 每次启动重写为空数组 —— 真实配置树 100% 由 patch 层组成。推论:你的 patch 可以按 `id` 覆盖前面层的行,用户也可以在自己的 profile 里覆盖你的行,所以默认值要给得保守。

## Win11 平台要点

| 事项 | 做法 |
| --- | --- |
| shell 栈 | 同一份 patch 里成对门控:`bash-sandbox`/`tool-bash` 带 `disabled: !!js process.platform === 'win32'`,孪生行 `pwsh-sandbox`/`tool-pwsh` 用取反表达式。每个宿主恰好挂载一套 |
| DSH 家目录 | `$DSH_HOME`,Windows 默认 `%USERPROFILE%\.dsh`。状态的默认落点是 `<DSH_HOME>/state/<plugin>` |
| 绝对路径 | schema 必须同时接受 POSIX `/…` 与 Windows `C:\…`,否则桌面安装填不进合法值 |
| 路径拼装 | 一律 `path.join`/`path.resolve`,不要手写 `/` 分隔与 `:` 路径分隔符(Windows 是 `;`) |
| 图标与元信息 | 启动时读取,改完必须重启 host;桌面壳扫插件库时另有一层 60 秒缓存 |
| 升级 host 之后 | 页面只应用与自身 boot 同版本的图,**必须 reload**;替换已安装包等于卸载+安装 |

## 图标与卡片元信息

设置 → 插件 里每张卡片的图标与标题**不来自插件代码**,由 `dsh-app-boot` 在不执行插件的前提下从包资源读取:

| 来源 | 规则 |
| --- | --- |
| `package.json.icon` | 包内相对路径,优先于 `./icon` 导出 |
| `exports["./icon"]` | 顶层 `icon` 缺省时才用 |
| 允许的格式 | SVG / PNG / JPEG / WebP |
| 体积上限 | 256 KiB(超过报 `icon exceeds 256 KiB`,卡片回退占位图) |
| 非法值 | 绝对路径、带 scheme 的值直接报错并把插件标成 `meta.error` |
| 标题描述 | `locale/en.json`、`locale/zh.json` 的 `meta.title` / `meta.description`;写成根级 `title` 会静默退回 `package.json` 的 `name`/`description` |
| 兜底 | `package.json` 的 `name` 与 `description` |

两者都要经过 `exports` 映射与 `files` 白名单,漏任一处界面只显示包名。

## 安装与验证

```sh
dsh plugin --profile web add ./path/to/pkg     # 首次使用会初始化 profile,base 作为第一个 bundle
dsh --profile web --dump-config                # 不启动,确认你的层在列表里
node --check lib/client.js                     # 客户端 artifact 语法门
pnpm pack:check                                # 确认 client.js、icon.svg、locale 进了 tarball
```

`dsh plugin --profile web add github:you/pkg` 拉的是**源码不是构建产物**,没有任何环节跑你的 build 脚本;要么发布预构建的 lib,要么提供自包含的 `prepare` 并让用户为 `allowBuilds` 授权。桌面与 Web 共用这套规则。

## 本仓库对照

| 协议项 | 状态 |
| --- | --- |
| `dsh.bundle.patch` + `cordis.patch.yml` 顶层数组 | 已满足 |
| `exports["."]`、`exports["./client"]`、`exports["./package.json"]`、`exports["./locale/*.json"]`、`exports["./icon"]` | 已满足 |
| `dsh.client.platform: "web"` 与 `inject` 列表 | 已满足;未用 `immediately`,面板走按需加载 |
| 客户端 artifact 形状 | 由 `tsdown` 产出 `lib/client.js` 的 CJS 半边,需按上文工厂形状签发 |
| `locale` 的 `meta.title` / `meta.description` | 已满足(中英各一份) |
| 图标 | 顶层 `icon` 与 `exports["./icon"]` 各一份 |
| `engines.dsh` | `^0.2.2-rc.5`,与当前 `next` 一致 |
| Win11 平台门控 | Agent preset 已按 `process.platform` 切到 pwsh 栈 |
| Win11 启动检查 | 已满足:PATH 经子进程 `env` 传入,不再依赖 POSIX 的 `env` 命令;命令名经 `PATHEXT` 解析 |
| Win11 worker shim | 已满足:POSIX 写 `sh` 脚本,Windows 写 `.cmd` 批处理;两者都从 PATH 移除 shim 目录,`gh`/`lark-cli` 在 Windows 上可用 |
| Win11 服务脚本 | 已满足:POSIX 用 `tmux`/`ps`,Windows 用 CIM 进程表与隐藏控制台;`stop` 发 SIGINT 或 Ctrl+Break,不强制结束 |

## 参考

- DSH 插件打包与层序:https://deepseek-harness.github.io/deepseek-harness/develop/basic/publish.md
- 客户端半边与插槽规则:https://github.com/codeasier/dsh-plugins/blob/main/docs/client-ui.md
- 图标与清单资源(dsh-doc `references/artwork.md`、`references/host-plugin.md` 的整理):https://github.com/westwall586/dsh-westwall-plugins/blob/main/docs/PLUGIN-GUIDE.md
- 桌面壳的形态参考:https://dshbase.com/zh/plugins/dsh-wx-desktop
