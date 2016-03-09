Context 是一个非常核心的的类，每一个请求都会产生一个 context 实例，示例代码:
```js
// request 
context.request;
context.req

//response
context.response
context.res

//query
context.query
context.req.query

//form
context.form
context.req.form
context.req.body


//files
context.files
context.req.files

//route
context.route

//route params
context.params
context.route.data

//params (params>query>form)
context.param; //params is function

//stream
context.stream

//text
context.text

//file
context.file

//status
context.status

//error
context.error

//notFound
context.notFound

//redirect
context.redirect

...
...

```