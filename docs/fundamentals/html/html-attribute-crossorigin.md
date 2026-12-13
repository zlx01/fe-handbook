# [HTML attribute: crossorigin](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/crossorigin)

## anonymous

A cross-origin request (i.e. with an [`Origin`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Origin) HTTP header) is performed, but no credential is sent (i.e. no cookie, X.509 certificate, or HTTP Basic authentication). If the server does not give credentials to the origin site (by not setting the [`Access-Control-Allow-Origin`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) HTTP header) the resource will be tainted and its usage restricted.

## use-credentials

A cross-origin request (i.e. with an `Origin` HTTP header) is performed along with a credential sent (i.e. a cookie, certificate, and/or HTTP Basic authentication is performed). If the server does not give credentials to the origin site (through [`Access-Control-Allow-Credentials`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) HTTP header), the resource will be *tainted* and its usage restricted.


## When to use the `crossorigin` attribute?

默认情况下（即未指定该属性时），CORS 根本不会使用。用户代理不会要求对资源进行完全访问的许可，在跨源请求的情况下，将根据相关元素的类型进行某些限制：

| 元素                    | 限制                                                         |
| ----------------------- | ------------------------------------------------------------ |
| `img`、`audio`、`video` | 当资源被放置在 \<canvas> 中时，元素会标记为[*被污染的*](https://developer.mozilla.org/zh-CN/docs/Web/HTML/How_to/CORS_enabled_image#安全性和"被污染"的_canvas)。 |
| `script`                | 对错误日志 [`window.onerror`](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/error_event) 的访问将会被限制。 |
| `link`                  | 使用了不合适的 `crossorigin` 标头的请求可能会被丢弃。        |


开启cors校验之后，跨域的script资源在运行出错的时候，window.onerror可以捕获到完整的错误信息。
