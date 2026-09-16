# Chunk 笔记

## React 相关的 Chunk

- 注意到 `useMemoCache()`(`chunk-zhnvc798.js`)，引用到它的都是 React 相关的，有 246 个
- 代码中出现 `for("react.` 的都是 react 相关的，有 4 个

React 代码如

```jsx
<div key="a" ref={myRef} className="box">hi</div>
```

会被编译成

```javascript
import { jsx } from "react/jsx-runtime";
jsx("div", { className: "box", children: "hi", key: "a", ref: myRef }, "a");
```

产生这样的输出

```javascript
{
  $$typeof: Symbol.for("react.transitional.element"),
  type: "div",
  key: "a",
  ref: myRef,
  props: { className: "box", children: "hi" }  // key/ref 已被剔除
}
```

这个 jsx 函数在 `chunk-kwtapczy.js`，实现是

```javascript
var v = Symbol.for("react.transitional.element"),
    x = Symbol.for("react.fragment");
function k(o, t, s) {
  var l = null;
  if (
    (s !== void 0 && (l = "" + s),
    t.key !== void 0 && (l = "" + t.key),
    "key" in t)
  ) {
    s = {};
    for (var E in t) E !== "key" && (s[E] = t[E]);
  } else s = t;
  return (
    (t = s.ref),
    { $$typeof: v, type: o, key: l, ref: t !== void 0 ? t : null, props: s }
  );
}
```

我们可以知道引用到 `chunk-kwtapczy.js` 的都是和 React 有关的（218个）。一个链路是这样的：

```javascript
chunk-qs63rzfp.js: 把它挂到 `/permissions` 命令上
chunk-0a82g62e.js: 具体的组件实现，如Auto Mode的Rule配置（见`https://code.claude.com/docs/en/auto-mode-config`），代码中有 `id: "automode", title: "Auto mode"`
chunk-kwtapczy.js: jsx()定义处
```

斜杠命令的处理

```
用户输入 "/permissions"
└─ chunk-eerwnvjy.js:2968   an.startsWith("/")
└─ chunk-eerwnvjy.js:2969   await import("./chunk-psenh9re.js")
└─ chunk-eerwnvjy.js:2970   await et(an, Un, $t, cn, {...}, …)
   └─ chunk-psenh9re.js:229   Uhr as processSlashCommand
      └─ chunk-s195n5de.js:874   await Ke(d, p, l, o, t, …)
         └─ chunk-s195n5de.js:1070   case "local-jsx"
            └─ chunk-s195n5de.js:1127   I = resolveCommandDialog?.(s)
               └─ chunk-qs63rzfp.js:4749   function a0(w)
                  └─ chunk-qs63rzfp.js:4706   permissions: () => import("./chunk-0a82g62e.js")
                     └─ chunk-s195n5de.js:1135   r.call(M, {…}, o, W ?? e)   ★
                        └─ chunk-0a82g62e.js:5105   var bC = async (i, u) => …
```

函数 `wy` (`chunk-eerwnvjy.js`)是一个非常关键的分发函数，它处理用户的输入，包括prompt mode和bash mode，图片粘贴等。

```
调用方 (CLI / bridge / 定时 / Slack / 插件)
        │
        ▼
      rHe  ── 编排：资源管理、标记、hooks、落库
        │
        ▼
      wy   ── 解析：输入分类、图片、斜杠、bash、附件、构造查询
        │
        ▼
   hc / processSlashCommand / processBashCommand
```

## Ink 相关的 Chunk

Ink 的入口函数是 `const renderNodeToScreenReaderOutput = (node, options): string`，import到这个模块的有158个chunk。

```
┌───────────────────────────────────────┬───────────────────────────────────────┬─────────────────────────┐
│               Ink 原版                 │          本 bundle 里的实现            │          位置           │
├───────────────────────────────────────┼───────────────────────────────────────┼─────────────────────────┤
│ renderer(node, isScreenReaderEnabled) │ 不存在(被拆解)                          │ —                       │
├───────────────────────────────────────┼───────────────────────────────────────┼─────────────────────────┤
│ renderNodeToOutput                    │ Au                                    │ chunk-5rs3h07b.js:17154 │
├───────────────────────────────────────┼───────────────────────────────────────┼─────────────────────────┤
│ renderNodeToScreenReaderOutput        │ $a                                    │ chunk-5rs3h07b.js:17907 │
├───────────────────────────────────────┼───────────────────────────────────────┼─────────────────────────┤
│ renderScreenReaderOutput 的驱动方      │ onRenderScreenReader() 方法            │ chunk-5rs3h07b.js:18982 │
├───────────────────────────────────────┼───────────────────────────────────────┼─────────────────────────┤
│ 外层入口                               │ Jd(node, stylePool) => (cfg) => Frame │ chunk-5rs3h07b.js:18067 │
└───────────────────────────────────────┴───────────────────────────────────────┴─────────────────────────┘
```

## zod相关的chunk

## mcp相关的chunk

这些很多和zod（`chunk-5ef0bk11.js`）有关。

(`chunk-5ef0bk11.js`)，以及包含`io.modelcontextprotocol`相关的chunk。

## Headless 模式

Headless（`chunk-p72d7p8s.js`）

```javascript
Lu(e)                          ← 创建 headless 会话
 │
 ├─ submitMessage (un)
 │    └─ Bn(turn)               ← 一轮完整流程
 │         ├─ Tl / la           ← system prompt / context
 │         ├─ ku                 ← 早退检查
 │         ├─ rHe               ← 用户输入提交编排
 │         │    └─ wy           ← 输入解析 / 查询分发
 │         ├─ U.enqueue         ← 投递到引擎
 │         └─ ve.next() 循环    ← 事件流处理 & yield
 │
 ├─ interrupt (N)
 ├─ setModel
 ├─ getMessages
 └─ dispose
```

```
_y(...)                                ← 顶层：headless 会话运行时
 │
 ├─ 订阅输入流 t.structuredInput
 │    ├─ control_request  → 处理各类控制指令（几十种 subtype）
 │    ├─ control_response → 转发/忽略
 │    ├─ bash_command     → 跑 bash
 │    ├─ workflow_launch  → 工作流
 │    └─ user             → 入队 → Ar() 触发 turn
 │
 ├─ Ar()  = 跑一轮（run turn）
 │    └─ Io = Lu(Ga(Ka()))   ← 创建 headless 会话对象（你前面解读的 Lu）
 │         └─ Io.submitMessage(...) → 事件流 → Ct.enqueue
 │
 ├─ MCP 管理（连接/重连/鉴权/缓存/懒加载）
 ├─ 权限模式 / 模型 / 设置 动态变更
 ├─ bridge（Remote Control）启停
 ├─ 定时任务、后台任务、团队/teammate
 └─ 收尾：flush、dispose、cleanup
```

```javascript
pN(e, t, o, d, _, E, I, O, v, C)
 │
 ├─ 策略/设置同步、advisor model
 ├─ 遥测、认证检查
 ├─ 参数校验（--resume / --rewind-files / 空白输入 / stream-json verbose）
 │
 ├─ 创建 transport le = Oy(t, C)
 ├─ 文件同步 / dir sync / home seed / 插件·hook·远程工具准入
 ├─ OAuth 刷新接线
 ├─ 权限提示、沙箱初始化
 │
 ├─ ★ 加载历史 Ay(...) → sn 等
 │    ├─ 恢复 agent / 模型 / fork
 │    ├─ rewindFiles（独立操作，做完退出）
 │    ├─ 恢复 worker 状态、孤儿任务、superseded、parked permission
 │
 ├─ ★ for await (Oe of _y(...))       ← 调用主运行时
 │    ├─ system/init 前缓冲
 │    ├─ stream-json → le.write
 │    ├─ 记录 result
 │    └─ 默认格式 → 打印
 │
 ├─ 按 outputFormat 输出最终结果
 │
 └─ 收尾：drain、退出码
```

main模块（`chunk-vdzfymn2.js`）

```
bi(v, k)                          ← 模式分派器（本函数）
 │
 ├─ ut → runHeadlessCloudCreate/Attach    （云）
 ├─ X  → 往云会话发消息                     （云）
 ├─ Bt → Kv 创建云会话                      （云）
 │
 └─ 本地：
      ├─ 构造 app state（Xa）
      ├─ MCP 连接（D1n.connect）
      ├─ session-start hooks（x8）
      │
      └─ runHeadless = pN(...)         ← headless 启动入口（你上一个问题）
           │
           ├─ Ay 加载历史
           ├─ st.initialize 沙箱
           │
           └─ _y(...)                  ← 主运行时
                │
                └─ Lu(...) → submitMessage → Bn → rHe → wy
```

```
ki(v)                              ← CLI 入口构建（本函数）
 │
 ├─ 定义 Commander 所有选项
 ├─ preAction 钩子：
 │    ├─ 初始化 storageV5 (R) / credentials (T)
 │    ├─ 迁移、sinks、终端标题
 │    ├─ 安全对话框 / 登录校验
 │    ├─ 内联插件加载、策略校验
 │    └─ 提前启动插件安装
 │
 └─ action：
      ├─ W = Eyn(L, pv())
      ├─ K = await x1n(...)         ← 核心准备
      ├─ exited → return
      ├─ prepared-headless → bi(K, W)          ★ 交给 bi
      └─ 其他 → runInteractiveSession(K, W)    ★ 交给交互式
           │
           └─ bi(...)               ← 模式分派（你上一个问题）
                └─ pN → _y → Lu → ...
```

```
Ba(v, k, O)                                  ← 进程入口
 │
 ├─ ki(...) → { program: R, withStorageV5: T, withStartupHandles: x }
 │
 ├─ 解析 argv：D = 有 --print？  N = 命中特殊选项？
 │
 ├─ if (D && !N)              → 直接 parseAsync        （headless 轻量路径）
 ├─ if (!isTTY(U) && !N)      → 直接 parseAsync        （无 UI 路径）
 └─ else                      → En(R, T) → parseAsync → Fnt()  （交互式完整路径）
        │
        └─ parseAsync 触发 ki 的 preAction + action
             ├─ preAction：初始化 storageV5/credentials、迁移、安全对话框、插件…
             └─ action：
                  ├─ K = x1n(...)
                  ├─ exited → return
                  ├─ prepared-headless → bi(K, W)     ★ headless
                  └─ 其他 → runInteractiveSession     ★ 交互式
```

```
Hw(v)                              ← 进程级 main()
 │
 ├─ 全局初始化（Qr/UQt/oi/BJn + exit 钩子）
 │
 ├─ --handle-uri？      → enableConfigs → handleDeepLinkUri → exit
 ├─ macOS URL handler？ → enableConfigs → handleUrlSchemeLaunch → exit
 ├─ kXn(argv) 非 null？ → enableConfigs → RXn 重写 argv（或报错退出）
 │
 └─ ni({ interactivity: detect })
     └─ Ba(O, R, v)                ← 进程入口（你上一个问题）
          └─ ki → action → x1n → bi / runInteractiveSession
               ├─ bi → pN → _y → Lu → submitMessage → rHe → wy
               └─ $a（交互式）
```
