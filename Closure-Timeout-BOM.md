window.name属性用于设置当前浏览器窗口的名字。它有一个特点，就是浏览器刷新后，该属性保持不变。
# setTimeout

- 浏览器的内核是多线程的，它们在内核制控下相互配合以保持同步，一个浏览器至少实现三个常驻线程：javascript引擎线程，GUI渲染线程，浏览器事件触发线程。
- javascript引擎是基于事件驱动单线程执行的.JS引擎一直等待着任务队列中任务的到来，然后加以处理，浏览器无论什么时候都只有一个JS线程在运行JS程序。
- 当界面需要重绘（Repaint）或由于某种操作引发回流(reflow)时,该线程就会执行。但需要注意 GUI渲染线程与JS引擎是互斥的，当JS引擎执行时GUI线程会被挂起，GUI更新会被保存在一个队列中等到JS引擎空闲时立即被执行。
- 当一个事件被触发时该线程会把事件添加到待处理队列的队尾，等待JS引擎的处理。这些事件可来自JavaScript引擎当前执行的代码块如setTimeOut、也可来自浏览器内核的其他线程如鼠标点击、AJAX异步请求等，但由于JS的单线程关系所有这些事件都得排队等待JS引擎处理。
### setTimeout(func, 0)的作用
* 让浏览器渲染当前的变化（很多浏览器UI render和js执行是放在一个线程中，线程阻塞会导致界面无法更新渲染）
* 重新评估”script is running too long”警告
* 改变代码块的执行顺序
# JS 获取元素尺寸
[reference](https://segmentfault.com/a/1190000007687940)
JS 中 element 对象提供 offsetHeight, scrollHeight, clientHeight  **写作height但每个都对应width**
- offsetHeight 可以用来计算元素的物理空间
- scrollHeight 用来计算可滚动容器的大小，包括不可见的部分
- clientHeight 表示可视区域，包括内容和 padding ，(无border)如果有滚动条，还需要减去滚动条的宽度。
- getComputedStyle 这个函数主要提供给我们元素 border 和 padding 宽度在内的一系列值
```
function trueStyle(element,pseduoElement){
     //IE不支持window.getComputedStyle()，支持element.currentStyle();
    return element.currentStyle ? element.currentStyle : window.getComputedStyle(element,pseduoElement);
}
let trueWidth = trueStyle(element).width;
let trueHeight = trueStyle(element).height;
```
- element.getBoundingClientRect() 会返回一个数组
```
test.getBoundingClientRect();
  bottom:108
  height:100
  left:13
  right:113
  top:8
  width:100
```
# URL编码 [ref：关于URL编码](http://www.ruanyifeng.com/blog/2010/02/url_encoding.html)
- 网址路径的编码，用的是utf-8编码。
- 查询字符串的编码，用的是操作系统的默认编码。
- GET和POST方法的编码，用的是网页的编码。
- 在Ajax调用中，IE总是采用GB2312编码（操作系统的默认编码），而Firefox总是采用utf-8编码。
###鉴于上述情况 采用js编码
- escape()（不推荐使用） 不能直接用于URL编码，它的真正作用是返回一个字符的Unicode编码值
- encodeURI()对整个URL进行编码，因此除了常见的符号以外，对其他一些在网址中有特殊含义的符号"; / ? : @ & = + $ , #"，也不进行编码。编码后，它输出符号的utf-8形式，并且在每个字节前加上%。对应的解码函数是decodeURI() encodeURI不会对单引号进行编码
- encodeURIComponent() 用于对URL的组成部分进行个别编码，而不用于对整个URL进行编码。
因此，"; / ? : @ & = + $ , #"，这些在encodeURI()中不被编码的符号，在encodeURIComponent()中统统会被编码。至于具体的编码方法，两者是一样。 
### 习题  
闭包累加
```
 function a(){
     var num=0;
     return function(){
     num++;
     return num;
}
}

   var b=a();      //获得函数 

   alert(b());  //1     //调用匿名函数 
   alert(b());  //2      //第二次调用匿名函数，实现累加
```
下面的代码输出多少？修改代码让 fnArr[i]() 输出 i。使用 两种以上的方法
```
    var fnArr = [];
    for (var i = 0; i < 10; i ++) {
        fnArr[i] =  function(){
    	    return i;
        };
    }
    console.log( fnArr[3]() );
//输出 10
//方案1
    var fnArr = [];
    for (var i = 0; i < 10; i ++) {
        function(i){
          fnArr[i] =  function(){
    	    return i;
          }
        }(i)
    }
//方案2
 var fnArr = [];
for(var i=0;i<10;i++){
  fnArr[i] = function(i){

    return function(){
      return i;
    }
  }(i);
}
```
封装一个汽车对象，通过如下方式获取汽车状态
```
 var Car = (function(){
    var speed = 0;
    function setSpeed(s){
        speed = s
    }
    function getSpeed(){
        return speed
    }
    function decelerate(){
      if(speed=0){
        return "stop"
      }
      speed-=10
      return speed
    }
    function accelerate(s){
      speed+=10
      return speed
    }
    function getStatus(){
      return (speed>0 ? "running":"stop")
    }
    return {
       setSpeed: setSpeed,
       getSpeed: getSpeed,
       accelerate: accelerate,
       getStatus:getStatus,
       decelerate:decelerate
    }
  
 })()
```
分析下面这段代码输出结果
```
var a = 1;
setTimeout(function(){
    a = 2;
    console.log(a);
}, 0);
var a ;
console.log(a);
a = 3;
console.log(a);
//1 变量已经声明 第二次声明无效果 
//3
//2 setTimeout会将任务自动排在线程最后
```
分析下面这段代码输出结果
```
var flag = true;
setTimeout(function(){
    flag = false;
},0)
while(flag){}
console.log(flag);
//报错 setTimeout在while执行后执行 flag始终为true while进程陷入循环
```
下面这段代码输出？如何输出delayer: 0, delayer:1...（使用闭包来实现）
```
for(var i=0;i<5;i++){
	(function (i){setTimeout(function(){
         console.log('delayer:' + i );
	}, 0)})(i);
}
```
如何获取元素的真实宽高
```
function trueStyle(element,pseduoElement){
     //IE不支持window.getComputedStyle()，支持element.currentStyle();
    return element.currentStyle ? element.currentStyle : window.getComputedStyle(element,pseduoElement);
}
let trueWidth = trueStyle(element).width;
let trueHeight = trueStyle(element).height;
```
URL 如何编码解码？为什么要编码？
- encodeURI()对整个URL进行编码
- encodeURIComponent() 用于对URL的组成部分进行个别编码 

RFC3986文档规定，Url中只允许包含英文字母（a-zA-Z）、数字（0-9）、-_.~4个特殊字符以及所有保留字符。RFC3986文档对Url的编解码问题做出了详细的建议，指出了哪些字符需要被编码才不会引起Url语义的转变，以及对为什么这些字符需要编码做出了相应的解释。
HTTP协议中通过URL传参是通过键值对形式进行的，格式上是以？、&和=为特征标识进行解析，如果键或者值的内容中包含这些符号，就会造成解析错误，所以要进行编码，用不会造成歧义的符号代替有歧义的符号。
判断用户的浏览器类型
```
function isAndroid(){
    return /Android/.test(navigator.userAgent);
}
funcnction isIphone(){
    return /iPhone/.test(navigator.userAgent);
}
function isIpad(){
    return /iPad/.test(navigator.userAgent);
}
function isIOS(){
    return /(iPad)|(iPhone)/i.test(navigator.userAgent);
}
```