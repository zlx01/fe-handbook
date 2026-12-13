# Web Worker：让 JavaScript 并行执行

## 1. Web Worker 解决什么问题？

假设页面需要处理一百万条数据：

```
const result = hugeArray.map(item => {
  return complexCalculation(item);
});
```

如果计算持续占用主线程几百毫秒，用户可能感受到：

* 点击无响应。
* 输入卡顿。
* 动画掉帧。
* 页面无法及时绘制。

Web Worker 可以把计算转移到其他线程。

![image-20261129130431952](assets/image-20261129130431952.png)

Worker 是独立的 JavaScript 执行环境，通常使用单独的线程运行；它不意味着必然创建一个新的浏览器进程。

## 2. Web Worker 的三种主要类型

| 类型             | 特点                                       | 适合场景             |
| ---------------- | ------------------------------------------ | -------------------- |
| Dedicated Worker | 专门供其所属上下文使用                     | 复杂计算、数据处理   |
| Shared Worker    | 可由符合共享条件的多个页面或上下文共同使用 | 多标签页共享后台逻辑 |
| Service Worker   | 事件驱动，有独立生命周期，可以拦截网络请求 | PWA、离线缓存、Push  |

其中：

* Dedicated Worker 是普通前端项目最常使用的类型。
* Shared Worker 共享需要满足同源和相关隔离、分区等条件。
* Service Worker 可能被浏览器停止、按需唤醒，不适合作为持续运行的计算线程。

## 3. Dedicated Worker 的实际使用

以 Vite / 现代前端构建项目为例。

### main.js：主线程

```js
const worker = new Worker(
  new URL("./calculate.worker.js", import.meta.url),
  { type: "module" }
);

// 向 Worker 发送任务
worker.postMessage({
  numbers: [1, 2, 3, 4, 5]
});

// 接收计算结果
worker.onmessage = (event) => {
  console.log("计算结果：", event.data);
};

// 捕获错误
worker.onerror = (error) => {
  console.error("Worker 出错：", error);
};

// 不再需要时销毁
// worker.terminate();
```

### calculate.worker.js：Worker 线程

```js
self.onmessage = (event) => {
  const { numbers } = event.data;

  const sum = numbers.reduce((a, b) => {
    return a + b;
  }, 0);

  self.postMessage(sum);
};
```

执行流程：

1. 主线程创建 Worker。
2. Worker 加载并执行自己的 JavaScript 模块。
3. 主线程通过 `postMessage` 发送数据。
4. Worker 收到 `message` 事件后开始计算。
5. Worker 将结果发送给主线程。
6. 主线程收到结果并更新页面。

这是真正的并发执行，不是把计算函数简单放进另一个宏任务。

MDN

## 4. Worker 为什么不能操作 DOM？

Worker 运行在独立的全局作用域中。

普通页面主线程使用：

```js
window
document
```

Worker 使用：

```js
self
globalThis
```

Worker 不能直接执行：

```js
document.querySelector("#app");
```

因为 Worker 没有页面的 `document` 对象。

这是浏览器设计上的限制，避免多个 JavaScript 线程直接并发修改同一 DOM 树。

但 Worker 可以使用不少 Web API，例如：

* `fetch`
* `WebSocket`
* `setTimeout`
* `Promise`
* `WebAssembly`
* `IndexedDB`
* `OffscreenCanvas`（在支持的环境中）

因此，Worker 不仅能做纯计算，还能参与数据获取和离屏图形处理。

## 5. 主线程和 Worker 之间如何传输数据？

有三种需要掌握的模式。

### ① Structured Clone：结构化克隆

默认情况下：

```js
worker.postMessage({
  name: "Lee",
  age: 30,
  list: [1, 2, 3]
});
```

数据通过结构化克隆算法传递。

Worker 拿到的是对应数据的独立副本，而不是直接共享原对象。

对于特别大的数据，复制可能产生明显的时间和内存开销。

### ② Transferable：转移所有权

例如：

```js
const buffer = new ArrayBuffer(1024 * 1024);

worker.postMessage(
  buffer,
  [buffer]
);

console.log(buffer.byteLength); // 0
```

这里将 `ArrayBuffer` 的底层内存转移给 Worker。

对于 `ArrayBuffer`，传输可以实现零拷贝，避免大数据复制；但源线程中的原 buffer 会被分离，无法再访问原数据。非常适合大型二进制数据传输。

### ③ SharedArrayBuffer：共享内存

```js
const buffer = new SharedArrayBuffer(1024);

worker.postMessage(buffer);
```

在满足安全隔离条件的环境中，主线程和 Worker 可以共享这段内存。

通过 `Atomics` 等机制进行同步。

它适合有特殊性能要求的场景，例如高性能计算、Wasm 多线程等。但需要考虑竞态条件和跨源隔离配置。

## 6. Worker 也有 Event Loop 吗？

有。

Worker 拥有自己的事件循环，可以处理任务和微任务。

例如：

```js
self.onmessage = () => {
  console.log("A");

  Promise.resolve().then(() => {
    console.log("C");
  });

  console.log("B");
};
```

输出：

```
A
B
C
```

Worker 内部同样遵循 JS 的执行顺序和微任务调度规则。

但 Worker 的事件循环与主页面事件循环是独立的。

所以，即使主线程正在运行耗时 JavaScript，Worker 仍然可以在其他线程推进计算。是否获得足够 CPU 时间则取决于操作系统调度和设备负载。

HTML 标准分别定义了 Window、Worker 和 Worklet 的事件循环。