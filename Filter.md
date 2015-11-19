Filter 可以在请求的不同阶段截获请求，进行相关逻辑处理后，继续向下处理请求或结束请求，一个完整的 filter 包括 4 个事件，如下

```javascript
//定义一个 Filter
function DemoFilter(){}

//在请求开始时
DemoFilter.prototype.onRequestBegin = function (context, next) {
    next();
};

//在收到数据时
DemoFilter.prototype.onReceived = function (context, next) {
    next();
};

//在向客户端响应内容时
DemoFilter.prototype.onResponse = function (context, next) {
    next();
};

//在请求即将结束时
DemoFilter.prototype.onRequestEnd = function (context, next) {
    next();
};
```

在应用中注册 Filter，一般在 [应用配置 app.json](应用配置 app.json) 中:
```js
{
    "filters":{
        "^/":"./filters/demo-filter.js"
    }
}
```

