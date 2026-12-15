# 浏览器页面可见性 API（Page Visibility API）

用户在手机上打开订单页，切到支付 App 付款，半分钟后又切回浏览器。这半分钟里，订单页可以暂停轮询。用户回来时，页面应该立刻查一次支付结果。

如果用户一直没回来，网页能知道自己什么时候被关闭吗？**浏览器没有提供可靠的“标签页已关闭”通知。** 页面变得不可见后，用户可能随时切回来，系统也可能直接回收后台进程。

## 读取可见性，监听变化

PC 上的 Chrome、Edge、Firefox、Safari 和移动端的 Android Chrome、iOS Safari 都支持 [Page Visibility API](https://developer.mozilla.org/zh-CN/docs/Web/API/Page_Visibility_API)。根据[现行 HTML 标准](https://html.spec.whatwg.org/multipage/interaction.html#page-visibility)，`document.visibilityState` 只有两个取值。

| `document.visibilityState` | `document.hidden` | 含义 |
| --- | --- | --- |
| `'visible'` | `false` | 浏览器认为用户能看到页面的至少一部分 |
| `'hidden'` | `true` | 浏览器认为页面不可见 |

两个属性都只读。状态改变时，`document` 会触发 [`visibilitychange`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/visibilitychange_event)。事件对象本身不带新状态，回调里要再读一次属性。

```js
function logVisibility() {
  console.log(document.visibilityState)
}

document.addEventListener('visibilitychange', logVisibility)
logVisibility()
```

最后一行容易漏掉。用户可以在后台标签页打开链接，此时脚本一开始就会读到 `hidden`。如果只监听变化，第一次收到通知可能已经是用户切过来的时候了。

```vue
<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const states = ref([])

function recordVisibility() {
  states.value = [...states.value.slice(-4), document.visibilityState]
}

onMounted(() => {
  document.addEventListener('visibilitychange', recordVisibility)
  recordVisibility()
})

onUnmounted(() => {
  document.removeEventListener('visibilitychange', recordVisibility)
})
</script>
```

## PC 和手机上，哪些操作会改变可见性？

| 操作 | 通常能观察到的变化 |
| --- | --- |
| PC 上把浏览器和编辑器并排放，点击编辑器 | 浏览器窗口失去焦点，页面仍是 `visible` |
| PC 上切换标签页或最小化窗口，再回到原页面 | `visible → hidden → visible` |
| 手机浏览器切到其他 App、回到主屏幕或锁屏，再回到原页面 | 如果原文档还在，通常也是 `visible → hidden → visible` |
| 手机切到其他 App 后，系统回收浏览器进程 | 切走时的 `hidden` 可能是最后一次通知。再次打开时可能需要重新加载 |
| 在前台刷新、跳转到另一份文档或关闭标签页 | 旧文档可能收到 `visibilitychange` 和 `pagehide`，无法靠它们区分这几种操作 |

早期代码常用 `window` 的 `blur` 和 `focus` 推测页面是否可见。试试表格第一行的操作，浏览器窗口会触发 `blur`，上面的记录却不会增加。你仍然看得见网页，只是键盘输入交给了编辑器。

## 只在订单页可见时轮询

下面用控制台日志模拟查询。打开页面或切回来时立即查一次，之后每 10 秒查一次。切走时清除定时器。

```js
function watchOrder(refresh) {
  let timer

  function sync() {
    clearInterval(timer)
    if (document.visibilityState === 'hidden') return

    refresh()
    timer = setInterval(refresh, 10_000)
  }

  document.addEventListener('visibilitychange', sync)
  sync()

  return () => {
    document.removeEventListener('visibilitychange', sync)
    clearInterval(timer)
  }
}

const stopWatching = watchOrder(() => {
  console.log('查询订单', new Date().toLocaleTimeString())
})
```

切走 30 秒再回来，控制台会立即多一条查询记录。清除定时器只能停止后续查询，已经发出的 `fetch` 请求若需要取消，可以用 [`AbortController`](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortController/abort)。

在单页应用中，用 [History API](https://developer.mozilla.org/zh-CN/docs/Web/API/History_API/Working_with_the_History_API) 从订单页切到商品页，文档可以一直保持 `visible`。因此还要在订单组件卸载时调用 `stopWatching()`。

## 隐藏之后，页面会卸载吗？

卸载意味着浏览器将销毁当前文档。切到后台时，文档可以继续留在内存里。浏览器可能限制定时器、冻结页面，也可能在内存紧张时丢弃它。假如标签页已经是 `hidden`，再从后台关闭它，可见性没有变化，不能指望再收到一次 `visibilitychange`。

跳转到另一个页面时，浏览器可能卸载旧文档，也可能把它连同 JavaScript 运行状态一起保存在[往返缓存（bfcache）](https://web.dev/articles/bfcache?hl=zh-cn)里。用户按后退键时，浏览器就能恢复原来的页面。用 `window` 上的两个事件观察这个过程。

```js
window.addEventListener('pagehide', (event) => {
  console.log(event.persisted ? '浏览器打算缓存页面' : '文档即将卸载')
})

window.addEventListener('pageshow', (event) => {
  if (event.persisted) console.log('页面已从往返缓存恢复')
})
```

`pagehide` 时的 `persisted === true` 只表示浏览器打算缓存，之后仍可能丢弃页面。只有在 `pageshow` 时读到 `persisted === true`，才能确认页面已从缓存恢复。首次加载也会触发 [`pageshow`](https://developer.mozilla.org/en-US/docs/Web/API/Window/pageshow_event)，甚至可以发生在后台标签页，所以判断当前是否可见仍要读 `document.visibilityState`。

### 什么时候保存数据？

在手机上，用户切走后直接从任务列表关掉浏览器，原页面可能收不到 [`pagehide`](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/pagehide_event)、`beforeunload` 或 `unload`。可以把切到 `hidden` 当作最后一次保存机会。

* 表单草稿在编辑过程中定期保存，转为 `hidden` 时再补存一次。
* 少量统计数据可以在这时用 [`navigator.sendBeacon()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Navigator/sendBeacon) 发送。返回 `true` 只表示浏览器已将请求加入队列。一次访问可能多次转为 `hidden`，别把每次切走都算作一次退出。


