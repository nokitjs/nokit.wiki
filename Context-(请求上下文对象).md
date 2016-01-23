Context 是一个非常核心的的类，每一个请求都会产生一个 context 实例，示例代码:
```js
// request 
context.request;
context.req

//response
context.response
context.res

//query
context.req.query
context.req.queryData

//form
context.req.form
context.req.formData
context.req.body

//files
context.req.files

//route
context.route

//route data
context.routeData
context.route.data

//params (query>form>route)
context.params; //params is function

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