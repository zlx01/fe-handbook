# Browser

* Chrome
* Firefox
* Opera
* Safari
* Edge
* IE
* Headless Browser
* WebView

## Chrome多进程架构

![浏览器多进程模型](./assets/Chrome多进程架构.svg)

主要进程包括：

| 进程              | 主要职责                                                     |
| ----------------- | ------------------------------------------------------------ |
| Browser Process   | 浏览器窗口、地址栏、导航、标签页管理、权限与进程协调         |
| Renderer Process  | 页面中的 JavaScript、HTML/CSS 处理、DOM、布局与部分渲染工作  |
| GPU / Viz Process | 图形合成、光栅化及 GPU 绘制等工作                            |
| Network Service   | 处理网络连接、HTTP 请求等；在 Chromium 中通常运行于独立的服务进程 |
| Utility Process   | 承载音视频、数据解码等各种辅助服务                           |
| Extension Process | 部分扩展程序的独立运行环境                                   |

### 一个标签页对应一个渲染进程吗？

不一定。

现代 Chrome 使用站点隔离（Site Isolation）机制。

例如：

```
<!-- a.com -->
<iframe src="https://b.com"></iframe>
```

页面 `a.com` 和跨站点 iframe `b.com` 可以分别运行在不同的渲染进程中。

同时，多个页面也可能在符合隔离规则的情况下共享渲染进程。

因此：

* 一个标签页可能涉及多个渲染进程。
* 一个渲染进程也可能承载多个页面或 frame。
* 页面跨站点导航时，可能切换渲染进程。

站点隔离主要是为了增强安全性和故障隔离。

### 渲染进程中有哪些线程？

这是前端开发最需要理解的部分。

#### ① 主线程（Main Thread）

页面的大部分 JavaScript 代码运行在这里。

主线程通常负责：

* 执行 JavaScript。
* DOM 操作。
* CSS 样式计算。
* Layout（布局）。
* 生成绘制指令。
* 处理点击、输入等事件。
* 运行页面事件循环。

注意：在 Chromium 中，JavaScript 的执行和很多渲染步骤共用主线程。

这意味着：

```js
while (true) {
  // 永不结束
}
```

这段代码持续占用主线程，页面便无法正常处理事件和更新渲染。

#### ② 合成线程（Compositor Thread）

负责参与图层合成、滚动、动画等工作。

某些不需要重新布局或绘制的动画，可以在合成线程上运行。

例如适当使用：

```
.box {
  transform: translateX(100px);
  opacity: 0.5;
}
```

这些属性的动画在满足图层合成等条件时，可能不依赖每一帧的主线程布局计算。

但不意味着所有 `transform` 和 `opacity` 动画都必然完全脱离主线程。

#### ③ 光栅化工作线程（Raster Threads）

负责将绘制指令转化为像素数据，支持并行处理图形区域。

#### ④ Worker 线程

通过 Web Worker API 创建，用于运行独立的 JavaScript 计算任务。

它们有自己的 JavaScript 执行环境，不会直接占用页面主线程的调用栈。

### 为什么 JavaScript 被称为单线程？

严格来说：JavaScript 语言本身并不要求整个浏览器只能有一个线程。

我们通常所说的“JS 单线程”，指的是一个页面主线程中的 JavaScript 执行模型。

在同一个 JavaScript 执行代理（Agent）中：

* 只有一个当前执行的 JavaScript 调用栈。
* 同步代码按顺序执行。
* 异步回调通过事件循环调度执行。
* 不会因为同时注册两个回调，就在同一个主线程中并行执行它们。

但是，Web Worker 可以创建其他独立的 JS 执行环境，实现真正的并行计算。







## Engine

### V8 engine

* JS 执行机制
* V8垃圾回收
* V8优化


### In Mobile Phone

在 iOS 上，Web 渲染引擎始终是 WebKit，与 Safari 和 Chrome 相同。iOS 上的 Chrome 实际上使用了 WebKit。

在 Android 上的渲染引擎通常是 Blink，与 Chrome 相同。

## 其他

### 浏览器的状态栏

![浏览器的状态栏](./assets/浏览器的状态栏.png)
