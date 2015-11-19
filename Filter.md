Filter 可以在请求的不同阶段截获请求，进行相关逻辑处理后，继续向下处理请求或结束请求，一个完整的 filter 包括 4 个事件，如下

```javascript
//在请求开始时
Filter.prototype.onRequestBegin = function (context, next) {
    next();
};

//在收到数据时
Filter.prototype.onReceived = function (context, next) {
    next();
};

//在向客户端响应内容时
Filter.prototype.onResponse = function (context, next) {
    next();
};

//在请求即将结束时
Filter.prototype.onRequestEnd = function (context, next) {
    next();
};
```