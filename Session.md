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