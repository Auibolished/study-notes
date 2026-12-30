# JavaScript：URL API，别手拼查询字符串

```js
const u = new URL("https://example.com/search?q=hello&page=1");
console.log(u.hostname);              // example.com
console.log(u.searchParams.get("q")); // hello

u.searchParams.set("page", "2");
u.searchParams.append("tag", "js");
console.log(u.toString());
// https://example.com/search?q=hello&page=2&tag=js

const params = new URLSearchParams({ q: "a b&c" });
console.log(params.toString()); // q=a+b%26c，自动编码
```

- 手拼 `?q=${value}` 遇到空格和 & 必坏，URLSearchParams 自动转义。
- `get` 取第一个，`getAll` 取同名全部值。
- 相对路径要给 base：`new URL("/api", "https://example.com")`。
