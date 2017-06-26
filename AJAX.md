- AJAX通过原生的XMLHttpRequest对象发出HTTP请求，得到服务器返回的数据后，再进行处理
1. 创建AJAX对象
2. 发出HTTP请求
3. 接收服务器传回的数据
4. 更新网页数据
- AJAX只能向同源网址（协议、域名、端口都相同）发出HTTP请求，如果发出跨源请求，就会报错
- 实际上，XMLHttpRequest可以报送各种数据，包括字符串和二进制，而且除了HTTP，它还支持通过其他协议传送（比如File和FTP）  
# [reference](https://segmentfault.com/a/1190000004322487)
# [XMLHttpRequest实例的属性](http://javascript.ruanyifeng.com/bom/ajax.html)
- readyState
- onreadystatechange (这个很特殊 没有用驼峰)
- response
- responseType
- responseText
- responseXML
- status
- statusText
- withCredentials
# [XMLHttpRequest实例的方法](http://javascript.ruanyifeng.com/bom/ajax.html)
- abort()
- getAllResponseHeaders()
- getResponseHeader()
- open()
- send() 注意，所有XMLHttpRequest的监听事件，都必须在send()方法调用之前设定
发送二进制数据，最好使用ArrayBufferView或Blob对象，这使得通过Ajax上传文件成为可能 
FormData类型可以用于构造表单数据。
- setRequestHeader()
- responseType (overrideMimeType()已过时)
# XMLHttpRequest实例的事件
- readyStateChange  -->readyState
- progress  -->upload
- load error abort
- loadend
# 文件上传
- POST enctype:application/x-www-form-urlencoded (default)
- POST enctype:multipart/form-data
- POST enctype:text/plain（don't use）
- GET （enctype neglect）

# XMLHttpRequestEventTarget接口定义了7个事件
1. onloadstart
2. onprogress
3. onabort
4. ontimeout
5. onerror
6. onload
7. onloadend
* 每一个XMLHttpRequest里面都有一个upload属性，而upload是一个XMLHttpRequestUpload对象
* XMLHttpRequest和XMLHttpRequestUpload都继承了同一个XMLHttpRequestEventTarget接口，所以xhr和xhr.upload都有第一条列举的7个事件
* onreadystatechange是XMLHttpRequest独有的事件
![事件触发](https://ooo.0o0.ooo/2017/06/25/594fb196bfb66.png)
# 事件触发顺序
1. 触发xhr.onreadystatechange(之后每次readyState变化时，都会触发一次)
2. 触发xhr.onloadstart
   //上传阶段开始：
3. 触发xhr.upload.onloadstart
4. 触发xhr.upload.onprogress
5. 触发xhr.upload.onload
6. 触发xhr.upload.onloadend
   //上传结束，下载阶段开始：
7. 触发xhr.onprogress
8. 触发xhr.onload
9. 触发xhr.onloadend
# 发生abort/timeout/error异常的处理
在请求的过程中，有可能发生 abort/timeout/error这3种异常。那么一旦发生这些异常，xhr后续会进行哪些处理呢？后续处理如下：  

1. 一旦发生abort或timeout或error异常，先立即中止当前请求
2. 将 readystate 置为4，并触发 xhr.onreadystatechange事件
3. 如果上传阶段还没有结束，则依次触发以下事件：
  - xhr.upload.onprogress
  - xhr.upload.[onabort或ontimeout或onerror]
  - xhr.upload.onloadend
4. 触发 xhr.onprogress事件
5. 触发 xhr.[onabort或ontimeout或onerror]事件
6. 触发xhr.onloadend 事件
# 通常在xhr.onload事件中注册成功回调？
```
  xhr.onload = function () {
    //如果请求成功
    if((xhr.status >= 200 && xhr.status < 300) || xhr.status == 304){
      //do successCallback
    }
  }
```


# Fetch API
# ajax 是什么？有什么作用？
AJAX是对Asynchronous Javascript +XML的简写，作用是使得向服务器请求额外的数据而不用刷新页面
### 优点：

- 更新数据而不需要刷新页面： 它能在不刷新整个页面的前提下与服务器通信维护数据，由于ajax是按照需求请求数据，避免发送那些没有改变的数据。
- 异步通信： 它与服务器使用异步的方式通信，不会打断用户的操作（卡死页面）。
- 前后端负载平衡： 可以将后端服务器的一些工作转移给客户端，利用客户端限制的能力来处理，减轻了服务器的负担。
- 数据与呈现分离： 利于分工，降低前后耦合。
### 缺点：

- 浏览器历史记录的遗失： 在使用AJAX对页面进行改变后，由于并没有刷新页面，没有改变页面的访问历史，当用户想要回到上一个状态时，无法使用浏览器提供的后退。
- AJAX的安全问题： AJAX的出现就像建立起了一直通服务器的另一条通道，容易遭受到一些攻击。
# 前后端开发联调需要注意哪些事情？后端接口完成前如何 mock 数据？
- 约定数据：名称、类型等
- 约定借口：名称、格式、参数等
- 根据约定整理成接口文档
前端人员可以自己使用服务器框架搭建一个模拟服务器环境，比如express&nodejs或xampp或server-mock。
# 点击按钮，使用 ajax 获取数据，如何在数据到来之前防止重复点击?

```
//添加一个状态锁 初始为true
let isDataLoad=true
btn.addEventListener("click",function(){
//状态为false时 直接返回不继续执行函数
  if(!isDataLoad){
    return
  }
  let xhr=new XMLHttpRequest()
  xhr.onreadystatechange=function(){
    if(xhr.readyState===4）
// readystate为4时 状态为为true
        isDataLoad=true
    }
  }

  xhr.open("GET",url)
  xhr.send()
//发送完数据后状态改为false
  isDataLoad=false
}
)
```
实现加载更多的功能
```
  <script>
let btn=document.querySelector("#btn")
let ol=document.querySelector("#ct")

let index=1
let length=5
let url="/getMore?index="+index+"&length="+length
let isDataLoad=true
btn.addEventListener("click",function(){
  if(!isDataLoad){
    return
  }
  let xhr=new XMLHttpRequest()
  xhr.onreadystatechange=function(){
    if(xhr.readyState===4  &&(xhr.status === 200 || xhr.status === 304)){
      let data =  JSON.parse(xhr.responseText)
      let fragment=document.createDocumentFragment()
      data.forEach(function (element) {
        let li=document.createElement("li")
        li.innerText=element
        fragment.appendChild(li)
        console.log(fragment);
      })
      ol.appendChild(fragment)
      index+=5
      url="/getMore?index="+index+"&length="+length
      isDataLoad=true
    }
  }

  xhr.open("GET",url)
  xhr.send()
  isDataLoad=false
}
)
  </script>
```