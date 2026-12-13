# 为什么需要标签模板语法？

Tagged Template Literals（标签模板）

### 1. 大部分场景确实没必要

例如：

```js
tag`Hello ${name}, age ${age}`
```

完全可以写成：

```js
tag(['Hello ', ', age ', ''], name, age)
```

后者甚至更直观。

如果只是字符串拼接、格式化，直接使用模板字符串就足够了。

### 2. 但它有一个比较重要的价值

让库能够分别获取静态字符串和动态表达式，而不需要自己解析整个字符串。

例如 SQL 查询库：

```js
const userId = 123

sql`SELECT * FROM users WHERE id = ${userId}`
```

库可以自动将其转换成参数化查询：

```js
{
  text: 'SELECT * FROM users WHERE id = ?',
  values: [123]
}
```

这样就能把 SQL 结构和参数分开处理，帮助防止 SQL 注入。

如果使用普通模板字符串：

```js
sql(`SELECT * FROM users WHERE id = ${userId}`)
```

传入函数时，变量已经被拼接进字符串，库无法直接区分哪些内容是 SQL 代码，哪些内容是动态参数。

当然，也可以设计成：

```js
sql('SELECT * FROM users WHERE id = ?', [userId])
```

同样能实现安全的参数化查询。

所以标签模板主要改善的是 API 使用体验，而不是提供不可替代的功能。
