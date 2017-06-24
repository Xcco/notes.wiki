- AJAX通过原生的XMLHttpRequest对象发出HTTP请求，得到服务器返回的数据后，再进行处理
1. 创建AJAX对象
2. 发出HTTP请求
3. 接收服务器传回的数据
4. 更新网页数据
- AJAX只能向同源网址（协议、域名、端口都相同）发出HTTP请求，如果发出跨源请求，就会报错
- 实际上，XMLHttpRequest可以报送各种数据，包括字符串和二进制，而且除了HTTP，它还支持通过其他协议传送（比如File和FTP）  

# [XMLHttpRequest实例的属性](http://javascript.ruanyifeng.com/bom/ajax.html)
- readyState
- onreadystatechange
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
# Fetch API