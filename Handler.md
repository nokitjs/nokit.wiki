Handler 在 nokit 的概念里，是指针对某一特时类型的请求的 “处理器”，比如 mvc、nsp、rest 都有一个对应的 handler 支持。

以一个简单的 favicon handler 举例：

```js
var fs = require("fs");
var path = require("path");

var FAVICON_PATH = "$./resources/favicons/favicon.ico";

var Handler = module.exports = function (server) {
    var self = this;
    self.server = server;
    self.configs = self.server.configs;
};

//处理请求
Handler.prototype.handle = function (context) {
    var self = this;
    context.request.physicalPathExists(function (exists) {
        if (!exists) {
            var resPath = self.server.resolvePath(FAVICON_PATH);
            context.request.setPhysicalPath(resPath);
        }
        self.next(context);
    });
};
```

在 app.json 中注册:
```js
{
...
    "handlers":{
        "^/favicon.icon$::favicon": "$./handlers/favicon",
        "^/favicon.ico$::favicon": "$./handlers/favicon",
    }
...
}
```