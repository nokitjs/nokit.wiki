每一个 Nokit 应用,通常都需要一个 “应用程序配置文件”，名为 web.json ，使用[命令行工具](命令行工具) ```nokit create``` 创建一个 "应用" 时，生成的项目模板会包含 web.json，如下是 web.json 示例，
```javascript
{
    //允许的 host ，如 abc.com
    "hosts": [], 

    //绑定到的端口，如查用 ```nokit start [端口]``` 指定了端口，将会忽略此处的配置
    "port": 8000, 

    //默认文档
    "defaults": ["index.html", "index.nsp"], 

    //HTTP 请求头信息，这是一个全局设置，在此设置的头信息，针对每一个请求都会有效
    "headers": {}, 

    //设定处理器，一般不会配置此节，当需要自定义 handler 时，才需配置
    "handlers": {
        "*": "./handlers/static" 
    },

    //此节不除非特殊需要，不要动
    "parsers": {
        "*": "./parsers/urlencoded"
        ...
    },

    //指定全司应用程序类，一般不必更改配置
    "global": "./global.js",

    //过滤器配置，这时一个常用的配置，比如在需要截获请求时
    "filters": {
        "^/" : "./xxxx.js"
    },

    //在请配置节可以自定义 “错误页面” 
    "template": {
        "pages": {
            "500": "./templates/500.html",
            "404": "./templates/404.html",
            "403": "./templates/403.html",
            "405": "./templates/405.html",
            "explore": "./templates/explore.html"
        },
        "compress": true
    },

    //指定 public 目录（用于存放静态资源）
    "folders": {
        "public": "./public"
    },

    //缓存配置
    "cache": {
        //需要进行缓存的文件（支持正则表达式）
        "match": [".html$", ".htm$", ".css$", ".js$", ".json$", ".xml$", ".svg$", ".txt$", ".text$", ".csv$", ".icon$", ".ico$", ".less$", ".sass$", ".md$", ".png$", ".jpg$", ".jpeg$", ".gif$", ".bmp$", ".swf$", ".ttf$", ".woff$", ".eot"],

        //缓存时间（0 则不进行缓存，不影响 lastModified）
        "maxAge": 1800,

        //条件缓存，可选值为 true|false ，启用后 match 匹配的文件会进行缓存，当文件发生变动时更新缓存
        "lastModified": true
    },

    //拒绝访问的类型，不要动这个配置节
    "denys": [".nsp.js$", ".nsp.html$", ".nsh.js$", "web.json$", "global.js$", "package.json$", ".tp$", ".tp.html$", ".tp.htm$", ".log$"],

    //配置 session 提供程序，当需要自定义 session 存储时需更改配置
    "session": {
        "state": true,
        "timeout": 1800,
        "provider": "$/core/session"
    },

    //提定启用 gzip 压缩的请求
    "compress": [".html$", ".htm$", ".css$", ".js$", ".json$", ".xml$", ".svg$", ".txt$", ".text$", ".md$", ".csv$"],

    //是否启用目录浏览
    "displayDir": true,

    //配置 log 提供程序，当需要自定义 log 存储时需更改配置
    "log": {
        "provider": "$/core/logger",
        "path": "./logs"
    },

    //配置 mime 
    "mimeType": {
        ...
    }
}
```

注意，web.json 中，所有需要配置路径的地方，有三种路径类型
1. ./xxx 常规路径，相对于 “应用根目录”
2. $./xxx $开头的路径，相对于 nokit 安装位置
3. #moduleName #开头的路径，模块名