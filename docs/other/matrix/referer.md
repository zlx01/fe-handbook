# Referer 请求头与 Referrer-Policy

用户打开商品详情页 `https://shop.example.com/products/42?from=search#reviews`。页面请求库存接口，同时从 CDN 加载商品图。

```html
<img src="https://cdn.example.com/42.jpg" alt="商品图" />
<script>
  fetch('/api/stock?id=42')
</script>
```

打开浏览器开发者工具，在 Network 里分别查看两条请求的 **Request Headers**。按现代浏览器的默认策略，库存接口收到的请求中有这样一行。

```http
Referer: https://shop.example.com/products/42?from=search
```

CDN 收到的却只有站点地址。

```http
Referer: https://shop.example.com/
```

两条请求来自同一个页面，为什么只有库存接口能看到商品路径和搜索来源？

## 谁决定发送多少来源信息？

**[`Referer`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Referer) 是请求头**，告诉服务器这次请求从哪里发起。**[`Referrer-Policy`](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Referrer-Policy) 是响应头**，可以为页面后续发出的请求指定来源策略。浏览器根据策略决定发送哪些信息，也可能完全省略 `Referer`。

两个名字的拼写确实不同。HTTP 请求头沿用了早期的拼写错误 `Referer`，后来的 `Referrer-Policy`、`referrerpolicy` 和 `document.referrer` 都使用正确的拼写。

页面没有指定策略时，[规范规定的默认值](https://w3c.github.io/webappsec-referrer-policy/#referrer-policies)是 `strict-origin-when-cross-origin`。可以分三种情况理解。

| 商品页发起的请求 | 判断依据 | 发送的 `Referer` |
| --- | --- | --- |
| 请求 `/api/stock?id=42` | 同源 | `https://shop.example.com/products/42?from=search` |
| 加载 `https://cdn.example.com/42.jpg` | 跨源，仍使用 HTTPS | `https://shop.example.com/` |
| 点击链接跳转到 `http://news.example.org/` | 从 HTTPS 降级到普通 HTTP | 不发送 |

**协议、主机名和端口**都相同才算同源。`shop.example.com` 和 `cdn.example.com` 的主机名不同，即使同属 `example.com`，也算跨源。

再看第一条请求。查询参数 `?from=search` 保留了，`#reviews` 却消失了。即使策略允许发送完整 URL，浏览器也会去掉片段标识符（`#` 及其后面的内容）和 URL 中的用户名、密码。因此，像 `https://shop.example.com/#/products/42` 这样的 Hash 路由，即使请求同源接口，服务端从 `Referer` 里也只能看到 `https://shop.example.com/`。

## 8 种策略怎么选？

沿用上面的商品页，表中“完整 URL”指保留路径和查询参数的来源地址，“仅源”指 `https://shop.example.com/`。最后一列假设浏览器允许这次降级请求发出。

| 策略 | 同源 | 跨源 HTTPS | HTTPS → 普通 HTTP |
| --- | --- | --- | --- |
| `strict-origin-when-cross-origin`（默认） | 完整 URL | 仅源 | 不发送 |
| `same-origin` | 完整 URL | 不发送 | 不发送 |
| `no-referrer` | 不发送 | 不发送 | 不发送 |
| `strict-origin` | 仅源 | 仅源 | 不发送 |
| `origin` | 仅源 | 仅源 | 仅源 |
| `origin-when-cross-origin` | 完整 URL | 仅源 | 仅源 |
| `no-referrer-when-downgrade` | 完整 URL | 完整 URL | 不发送 |
| `unsafe-url` | 完整 URL | 完整 URL | 完整 URL |

如果库存接口需要知道具体商品页，但 CDN 连站点地址也不需要知道，可以选 `same-origin`。如果连同源服务的日志里也不希望出现商品路径和查询参数，可以选 `strict-origin`。如果完全不需要来源信息，选 `no-referrer`。

注意 `unsafe-url` 会把路径和查询参数发给第三方，甚至允许通过明文 HTTP 发送。不要把令牌等敏感数据放进 URL。即使设置了 `no-referrer`，目标 URL 自己携带的参数仍然会发给目标服务器。

## 在哪里设置策略？

### 整个页面

要让商品页只在同源请求中发送来源，服务端可以在返回**商品页 HTML** 时设置响应头。

```http
Referrer-Policy: same-origin
```

这一点很容易配错。如果只在库存接口的响应里加上这个头，浏览器收到响应时，查询库存的请求早就发出去了。

如果只能修改 HTML，可以把下面的标签放在 `<head>` 的开头，在加载图片、脚本等资源之前声明策略。

```html
<meta name="referrer" content="same-origin" />
```

### 单张图片或单个链接

如果页面沿用默认策略，只想对某个资源隐藏来源，可以在对应元素上设置 `referrerpolicy`。

```html
<img src="https://cdn.example.com/42.jpg" alt="商品图" referrerpolicy="no-referrer" />

<a href="https://help.example.org/" referrerpolicy="no-referrer">查看帮助</a>
<a href="https://help.example.org/" rel="noreferrer">查看帮助</a>
```

两条链接都不会发送 `Referer`。注意 `rel` 的值是 `noreferrer`，中间没有连字符。可以在本篇文章的外部链接上用开发者工具检查元素，手册也为这些链接添加了 `rel="nofollow noopener noreferrer"`。

### 单次 fetch 请求

浏览器会管理 [`Referer` 请求头](https://developer.mozilla.org/en-US/docs/Glossary/Forbidden_request_header)，不能用 `headers: { Referer: '...' }` 随意指定。用 [`referrerPolicy`](https://developer.mozilla.org/en-US/docs/Web/API/RequestInit#referrerpolicy) 控制这次请求发送多少来源信息。

```js
// 同源请求也只发送 Referer: https://shop.example.com/
fetch('/api/stock?id=42', { referrerPolicy: 'strict-origin' })

// 这次请求不发送 Referer
fetch('/api/stock?id=42', { referrerPolicy: 'no-referrer' })
```

如果想知道用户从哪个页面跳到了商品页，可以在商品页读取 [`document.referrer`](https://developer.mozilla.org/zh-CN/docs/Web/API/Document/referrer)。它记录的是**进入当前文档时的来源**，直接在地址栏输入网址时通常为空字符串。要确认**当前页面发出的请求**带了什么，查看 Network 中的请求头或服务端日志。

## 本地实验：让服务器显示收到的 Referer

把下面的代码保存为 `referer.mjs`，运行 `node referer.mjs`。同一台机器上用两个端口就能模拟跨源，无需配置域名。

```js
import { createServer } from 'node:http'

function handleRequest(req, res) {
  if (req.url === '/echo') {
    res.setHeader('Content-Type', 'text/plain; charset=utf-8')
    res.end(req.headers.referer ?? '没有 Referer 请求头')
    return
  }

  res.setHeader('Content-Type', 'text/html; charset=utf-8')
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin')
  res.end(`
    <p>同源</p>
    <iframe title="同源" src="/echo" width="100%" height="60"></iframe>
    <p>跨源</p>
    <iframe title="跨源" src="http://127.0.0.1:3001/echo" width="100%" height="60"></iframe>
    <p>同源，单独设置 no-referrer</p>
    <iframe title="隐藏来源" src="/echo" referrerpolicy="no-referrer" width="100%" height="60"></iframe>
  `)
}

for (const port of [3000, 3001]) {
  createServer(handleRequest).listen(port, '127.0.0.1')
}
```

在浏览器中打开 `http://127.0.0.1:3000/products/42?from=search#reviews`，三个框里依次显示服务端读取到的结果。

```text
http://127.0.0.1:3000/products/42?from=search
http://127.0.0.1:3000/
没有 Referer 请求头
```

把代码里的 `strict-origin-when-cross-origin` 改成 `same-origin`，重启服务再刷新页面。只有第二个框会改变。它请求的是 3001 端口，和页面的 3000 端口不同，所以这次也收不到 `Referer` 了。
