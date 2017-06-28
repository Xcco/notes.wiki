[JavaScript 跨域总结与解决办法](http://www.cnblogs.com/rainman/archive/2011/02/20/1959325.html)
# 什么是同源策略
### 含义
1995年，同源政策由 Netscape 公司引入浏览器。目前，所有浏览器都实行这个政策。  
最初，它的含义是指，A网页设置的 Cookie，B网页不能打开，除非这两个网页“同源”。所谓“同源”指的是”三个相同“。
* 协议相同
* 域名相同
* 端口相同
### 目的
同源政策的目的，是为了保证用户信息的安全，防止恶意的网站窃取数据。
### 限制范围
* Cookie、LocalStorage 和 IndexedDB 无法读取。
* DOM 无法获得。
* AJAX 请求不能发送。
#  什么是跨域？跨域有几种实现形式
允许不同域的接口进行交互  
* 降域
* postMessage
* JSONP
* WebSocket
* CORS
# JSONP 的原理
网页通过添加一个<script>元素，向服务器请求JSON数据，这种做法不受同源政策限制；服务器收到请求后，将数据放在一个指定名字的回调函数里传回来。
### 注意点：
请求的查询字符串有一个callback参数，用来指定回调函数的名字，这对于JSONP是必需的。
返回作为参数的JSON数据被视为JavaScript对象，而不是字符串，因此避免了使用JSON.parse的步骤。  
JSONP只支持GET请求，CORS支持所有类型的HTTP请求。JSONP的优势在于支持老式浏览器，以及可以向不支持CORS的网站请求数据。
# postMessage
HTML5引入的一个全新的API：跨文档通信 API（Cross-document messaging）。  
这个API为window对象新增了一个window.postMessage方法，允许跨窗口通信，不论这两个窗口是否同源  
postMessage方法的第一个参数是具体的信息内容，第二个参数是接收消息的窗口的源（origin），即“协议 + 域名 + 端口”。也可以设为*，表示不限制域名，向所有窗口发送。
```
var popup = window.open('http://bbb.com', 'title');
popup.postMessage('Hello World!', 'http://bbb.com');
```
### 父窗口和子窗口都可以通过message事件，监听对方的消息。
message事件的事件对象event，提供以下三个属性。 
* event.source：发送消息的窗口
* event.origin: 消息发向的网址
* event.data: 消息内容
```
window.addEventListener('message', receiveMessage);
function receiveMessage(event) {
  if (event.origin !== 'http://aaa.com') return;
  if (event.data === 'Hello World') {
      event.source.postMessage('Hello', event.origin);
  } else {
    console.log(event.data);
  }
}
```
通过window.postMessage，读写其他窗口的 LocalStorage 也成为了可能。
# 降域 片段识别符



