# Web Application Security

## Reference

- https://owasp.org/
- https://cheatsheetseries.owasp.org/index.html

## XSS (Cross-site scripting)

- https://en.wikipedia.org/wiki/Cross-site_scripting
- https://www.jianshu.com/p/4fcb4b411a66

## 防御XSS

- 字符转义


## CSRF (Cross-site request forgery)

- https://en.wikipedia.org/wiki/Cross-site_request_forgery
- https://www.cnblogs.com/hyddd/archive/2009/04/09/1432744.html
- https://blog.csdn.net/qq_43437874/article/details/118676337

> 所谓 CSRF 攻击，就是使用真实的 Cookie 进行恶意行为。比如，用户访问 B 网站，页面上有一张来自 A 图站的图片，这时浏览器就会向 A 网站发出请求，并带上 A 网站的 Cookie。如果这张图片的 URL 被精心伪造过（比如是划款请求），麻烦就来了。因为 A 网站的服务器会以为，这个请求是真实的请求，因为 Cookie是对的，从而授权进行各种操作。浏览器为 Cookie 新增了一个 SameSite 属性，明确规定访问 B 网站时向 A 网站发出的请求，一律不许带上 Cookie

## 防御CSRF

- 验证 HTTP Referer 字段
- 随机Token
- 验证码

