### Session 的基本应用
##### 获取一个 session
```js
context.session.get("key",function(val){
    //use val
};
```

##### 设置一个 session
```js
context.session.set("key","hello",function(){
    //设置成功后的回调
});
```

##### 移除一个 session
```js
context.session.remove("key",function(){
    //移动成功后的回调
});
```

nokit 默认内置了基于 process memory 的 SessionStore，但通过在 cluster 或多台服务器部署时，我们需要共享的 session，可以使用基于 redis 的 SessionStore

安装:
```
npm install nokit-session-redis [-save]
```

使用(配置 app.json):
```js
{
   ...
   "session": {
        "provider": "nokit-session-redis",
        "host": "localhost",
        "port": 6379
   }
   ...
}
```


GitHub: [https://github.com/nokitjs/nokit-session-redis](https://github.com/nokitjs/nokit-session-redis)