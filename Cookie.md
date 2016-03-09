设置一个 cookie
```js
context.cookie.set(name,value,options);
```

读取一个 cookie
```js
var cookieValue = context.cookie.get(name);
console.log(cookieValue);
```

移除一个 cookie
```js
context.cookie.remove(name);
```