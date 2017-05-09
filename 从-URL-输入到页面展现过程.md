#1.域名解析
###1.1相关概念
**URL（Uniform Resource Locator）**: 统一资源定位符，用于定位互联网上的资源
常见协议：http、https、ftp、file 协议  
         // 表示与当前页面协议保持一致

**互联网协议地址（IP Address）**：是分配给网络上使用网际协议（英语：Internet Protocol, IP）的设备的数字标签。常见的IP地址分为IPv4与IPv6两大类。

**域名（ DN ）**：是由一串用点分隔的名字组成的Internet上某一台计算机或计算机组的名称，用于在数据传输时标识计算机的电子方位。

**网域名称系统（DNS）**：是因特网的一项核心服务，它作为可以将域名和IP地址相互映射的一个分布式数据库，能够使人更方便的访问互联网，而不用去记住能够被机器直接读取的IP地址数串。
###1.2域名解析的流程
1.浏览器缓存 – 浏览器会缓存DNS记录一段时间
2.系统缓存 - 从 Hosts 文件查找是否有该域名和对应 IP
3.路由器缓存 – 一般路由器也会缓存域名信息
4.ISP DNS 缓存 – 比如到电信的 DNS 上查找缓存
5.如果都没有找到，则向根域名服务器查找域名对应IP，根域名服务器把请求转发到下一级，知道找到 IP

找到了IP，web服务器接收到用户请求后，把request发给相应的代码处理或者转给其他服务器。

- 8.8.8.8 ：8.8.8.8是一个IP地址，是Google提供的免费DNS服务器的IP地址114.114.114.114 ：是国内第一个、全球第三个开放的DNS服务地址,又称114DNS
- DNS劫持：DNS劫持又称域名劫持，是指在劫持的网络范围内拦截域名解析的请求，分析请求的域名，把审查范围以外的请求放行，否则返回假的IP地址或者什么都不做使请求失去响应，其效果就是对特定的网络不能反应或访问的是假网址。

#2.服务器处理
服务器是一台安装系统的机器，常见的系统如Linux、windows server 2012等系统里安装的处理请求的应用叫 **Web server**（web服务器）常见的 web服务器有 Apache、Nginx、IIS、Lighttpdweb服务器接收用户的Request 交给网站代码，或者接受请求反向代理到其他 web服务器
![](http://upload-images.jianshu.io/upload_images/5355448-610b9afa59f0c412.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#3.网站处理
![](http://upload-images.jianshu.io/upload_images/5355448-0cc70920d781f71e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
MVC 模型(model)-视图(view)-控制器(controller)
- 控制器（Controller）- 负责转发请求，对请求进行处理。
- 视图（View） - 界面设计人员进行图形界面设计。
- 模型（Model） - 程序员编写程序应有的功能（实现算法等等）、数据库专家进行数据管理和数据库设计(可以实现具体的功能)。

#4.浏览器处理
###解析过程：
HTML字符串被浏览器接受后被一句句读取解析
解析到link 标签后重新发送请求获取css；解析到 script标签后发送请求获取 js，并执行代码
解析到img 标签后发送请求获取图片资源

###绘制网页：
浏览器根据 HTML 和 CSS 计算得到渲染树，绘制到屏幕上，js 会被执行