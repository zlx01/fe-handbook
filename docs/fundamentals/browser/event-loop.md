# Event Loop

## 1. 为什么需要事件循环？

先看代码：

```
console.log("开始");

setTimeout(() => {
  console.log("定时器执行");
}, 1000);

console.log("结束");
```

输出：

```
开始
结束
定时器执行
```

如果 JS 只能顺序执行，为什么定时器没有阻塞代码？

因为：

1. JS 主线程执行 `setTimeout`，向浏览器注册计时任务。
2. 主线程继续执行下面的同步代码。
3. 浏览器在满足计时条件后，使定时器回调成为可执行任务。
4. 事件循环在适当的时候执行这个回调。

关键点是：

异步能力由浏览器运行环境提供，异步回调仍然需要被事件循环调度。



## 2. Event Loop 的组成

在浏览器中，理解事件循环主要需要三个概念：

* Task：任务，传统教程经常称为宏任务（Macrotask）。
* Microtask：微任务。
* Rendering：渲染更新阶段。

![](./assets/event-loop.svg)

按照 HTML 标准，事件循环会协调任务选择、微任务检查点以及渲染更新。浏览器并不保证每次循环都进行页面绘制。

### Task（宏任务）

常见任务来源：

| 来源     | 示例                             |
| -------- | -------------------------------- |
| 脚本执行 | 初次运行 ``                      |
| 定时器   | `setTimeout`、`setInterval` 回调 |
| 用户事件 | `click`、`keydown` 等事件任务    |
| 网络事件 | 网络操作相关事件和回调           |
| 消息事件 | `postMessage`、`MessageChannel`  |
| 任务调度 | `scheduler.postTask()`           |

注意：所谓“宏任务”主要是教学中用于和微任务区分的名称，HTML 标准正式使用的是 Task。

而且，浏览器不只有一个简单的宏任务 FIFO 队列。它可以维护多个任务队列、任务源及调度优先级。

### Microtask（微任务）

常见微任务来源：

| 来源         | 示例                                       |
| ------------ | ------------------------------------------ |
| Promise 回调 | `Promise.then()`、`.catch()`、`.finally()` |
| async/await  | `await` 后续的异步执行部分                 |
| 显式微任务   | `queueMicrotask()`                         |
| DOM 观察     | `MutationObserver` 回调                    |

注意：

```js
new Promise((resolve) => {
  console.log("同步执行");
  resolve();
}).then(() => {
  console.log("微任务执行");
});
```

`new Promise()` 的执行器是同步代码，只有 `.then()` 对应的回调才会异步执行。

## 3. 宏任务和微任务的执行顺序

看一个经典例子：

```js
console.log("A");

setTimeout(() => {
  console.log("F");
}, 0);

Promise.resolve().then(() => {
  console.log("C");

  queueMicrotask(() => {
    console.log("E");
  });
});

queueMicrotask(() => {
  console.log("D");
});

console.log("B");
```

![image-20261129125809052](assets/image-20261129125809052.png)

执行过程：

1. 运行同步代码，输出 `A`。
2. 注册定时器任务。
3. 注册 Promise 微任务 `C`。
4. 注册微任务 `D`。
5. 输出 `B`，当前同步代码结束。
6. 执行微任务 `C`，期间新增微任务 `E`。
7. 执行微任务 `D`。
8. 执行微任务 `E`。
9. 微任务队列清空，事件循环随后才有机会执行定时器任务，输出 `F`。

这里最重要的规律是：

执行微任务时，如果产生了新的微任务，新微任务也会在本次微任务检查点中执行，直到队列清空。

## 4.async/await 为什么属于微任务机制？

```js
async function test() {
  console.log(1);

  await Promise.resolve();

  console.log(3);
}

test();

console.log(2);

// 输出：1 2 3
```

原因：

* `await` 前面的代码同步执行。
* `await` 会暂停当前 async 函数。
* Promise 满足继续执行的条件后，后续代码通过 Promise 的微任务机制恢复执行。

因此，`await` 并不等同于“创建新的线程”。

### 一个非常重要的陷阱

```js
async function heavyTask() {
  while (true) {
    await Promise.resolve();
  }
}
```

虽然使用了 `await`，但它不能有效地向浏览器让出主线程。

因为每次恢复执行都会进入微任务，微任务持续产生新的微任务，事件循环可能一直无法进入正常的渲染更新阶段。

所以：`await Promise.resolve()` 不能当作让浏览器渲染的工具。

## 5. Event Loop 和页面渲染的关系

```js
const box = document.querySelector(".box");

box.style.width = "200px";
box.style.height = "200px";

console.log("执行结束");
```

设置样式不意味着浏览器马上把像素显示到屏幕上。

通常，浏览器会在合适的渲染时机完成必要的工作：

1. 样式计算（Style）。
2. 布局（Layout）。
3. 绘制记录（Paint）。
4. 合成（Composite）。
5. 最终显示。

部分渲染工作可以在其他线程或 GPU 进程完成。

同时，读取某些布局属性可能触发同步布局计算，例如在样式尚未更新时读取 `offsetWidth`。

### requestAnimationFrame 在哪里执行？

```js
requestAnimationFrame(() => {
  console.log("准备渲染下一帧");
});
```

`requestAnimationFrame` 的回调通常在下一次相关页面重绘之前执行。

它不是普通的定时器任务，也不是 Promise 微任务，而是与浏览器渲染更新协调的回调机制。

需要特别注意：

* `requestAnimationFrame` 不等于固定每 16.67ms 执行。
* 高刷新率屏幕可能采用更高的帧率。
* 后台标签页可能暂停或限制回调。
* rAF 回调里的大量同步代码同样可能阻塞渲染。

## 6. setTimeout(fn, 0) 为什么不是立即执行？

```js
setTimeout(() => {
  console.log("timer");
}, 0);
```

除了传统的 `setTimeout`，现代浏览器提供了更明确的任务调度能力。

例如 `scheduler.postTask()`：

```js
if (globalThis.scheduler?.postTask) {
  scheduler.postTask(
    () => {
      console.log("后台任务");
    },
    {
      priority: "background"
    }
  );
}
```

可以指定的常见优先级包括：

* `user-blocking`：影响当前交互的高优先级任务。
* `user-visible`：一般用户可见工作。
* `background`：后台非紧急工作。

还有 `scheduler.yield()`：

```js
async function processLargeData(data) {
  for (let i = 0; i < data.length; i += 1000) {
    processChunk(data.slice(i, i + 1000));

    if (globalThis.scheduler?.yield) {
      await scheduler.yield();
    } else {
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
}
```

它可以让长任务分段执行，把执行机会交还给浏览器，使页面有机会处理输入和渲染。

`postTask` 和 `yield` 仍需要根据目标浏览器做兼容性检测。
