设置一个 cookie
```js
context.response.cookie.set(name,value,options);
```

读取一个 cookie
```js
var cookieValue = context.request.cookie.get(name);
console.log(cookieValue);
```

移除一个 cookie
```js
context.response.remove(name);
```