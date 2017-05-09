#class 和 id 的使用场景?
- class在使用时可以将多个标签设为同一类，一个页面中可以有多个class
- id在使用时每个页面中的id是唯一的
#CSS选择器常见的有几种?
##基础选择器
```
 *     通用元素选择器，匹配页面任何元素（这也就决定了我们很少使用）
#id   id选择器，匹配特定id的元素
.class	类选择器，匹配class包含(不是等于)特定类的元素
element	标签选择器
```
##组合选择器
```
E,F	多元素选择器，用,分隔，同时匹配元素E或元素F
E F	后代选择器，用空格分隔，匹配E元素所有的后代（不只是子元素、子元素向下递归）元素F
E>F	子元素选择器，用>分隔，匹配E元素的所有直接子元素
E+F	直接相邻选择器，匹配E元素之后的相邻的同级元素F
E~F	普通相邻选择器（弟弟选择器），匹配E元素之后的同级元素F（无论直接相邻与否）
.class1.class2	id和class选择器和选择器连写的时候中间没有分隔符，.和 # 本身充当分隔符的元素
element#id	id和class选择器和选择器连写的时候中间没有分隔符，.和 #本身充当分隔符的元素
```
##属性选择器
```
E[attr]	匹配所有具有属性为attr的元素（div[id]能选择所有具有id属性的div）
E[attr=value]	匹配所有属性为value的元素（div[type=text]匹配id=text的div）
E[attr~=value]	匹配所有属性attr具有多个空格分隔，其中一个值等于value的元素
E[attr ^=value]	匹配属性attr的值以value开头的元素
E[attr $=value]	匹配属性attr的值以value结尾的元素
E[attr *=value]	匹配属性attr的值包含value的元素
```
##伪类选择器（均为判断自身的父元素的子元素）
```
E:first-child	匹配元素E的父元素的第一个子元素
E:last-child	匹配元素e的父元素的最后一个子元素
E:nth-child(n)	匹配其父元素的第n个子元素，第一个编号为1
E:first-of-type	匹配父元素下使用同种标签的第一个子元素，等同于nth-of-type(1)
E:hover	匹配鼠标悬停智商的e元素
E:focus	匹配获得焦点的e元素
```
##伪元素选择器
```
E::first-line	匹配E元素的第一行
E::first-letter	匹配E元素的第一个字母
E::before	在e元素之前插入生成的内容
E::after	在e元素之后插入生成的内容
```

** ::before ::after默认display为inline 要设置block 或absolute使其显现
伪元素必须要有content
块级元素才有伪元素**

#选择器的优先级是怎样的?对于复杂场景如何计算优先级？
1.属性后+!important：p {color:#ccc!important;}
2.内联样式：
3.id选择器： #id
4.类选择器： .class
5.伪类选择器：a:link
6.属性选择器：h1{}
7.标签选择器：p[XXX]
8.通用选择器：*   （通配符的权重要大于继承）
9.浏览器自定义

- 根据组合选择器按照以下规则统计各类选择器的个数：
行内样式 --> 统计值为a
ID选择器 --> 统计值为b
类、属性选择器、伪类选择器 --> 统计为c
标签选择器、伪类选择器 --> 统计为d
- 先比较a值的大小，a值大的则优先级高;如果a值相等，则再比较b值的大小，b值大的优先级高；如果b值相等，则比较c值的大小，c值大的优先级高；如果c值相等，则比较d值的大小，d值大的优先级高；

#a:link, a:hover, a:active, a:visited 的顺序是怎样的？ 为什么？
写在下方的会覆盖写在上方的，因此顺序是：
```
a:link
a:active
a:hover
a:visited
```
#以下选择器分别是什么意思?
```
#header{
}                                                           id为header的元素
.header{
}                                                          类为header的元素
.header .logo{
}                                                          类为header的元素下所有类为logo的子元素
.header.mobile{
}                                                          同时拥有类为header和mobile的元素
.header p, .header h3{
}                                                          类为header父元素下的p和h3子元素              
#header .nav>li{
}                                                          id为header下类为nav元素中直接li子元素  
#header a:hover{
}                                                          id为header元素下 a元素hover状态
#header .logo~p{
}                                                          id为header元素下类为logo元素之后的同级p元素 
#header input[type="text"]{
}                                                           id为header元素下所有type属性为text的input元素
```
#列出你知道的伪类选择器
```
E:first-child	匹配元素E的第一个子元素
E:link	匹配所有未被点击的链接
E:visited	匹配所有已被点击的链接
E:active	匹配鼠标已经其上按下、还没有释放的E元素
E:hover	匹配鼠标悬停其上的E元素
E:enabled	匹配表单中可用的元素
E:disabled	匹配表单中禁用的元素
E:checked	匹配表单中被选中的radio或checkbox元素
E::selection	匹配用户当前选中的元素
E:nth-child(n)	匹配其父元素的第n个子元素，第一个编号为1
E:nth-last-child(n)	匹配其父元素的倒数第n个子元素，第一个编号为1
E:nth-of-type(n)	与:nth-child()作用类似，但是仅匹配使用同种标签的元素
E:nth-last-of-type(n)	与:nth-last-child() 作用类似，但是仅匹配使用同种标签的元素
E:last-child	匹配父元素的最后一个子元素，等同于:nth-last-child(1)
E:first-of-type	匹配父元素下使用同种标签的第一个子元素，等同于:nth-of-type(1)
E:last-of-type	匹配父元素下使用同种标签的最后一个子元素，等同于:nth-last-of-type(1)
E:only-child	匹配父元素下仅有的一个子元素，等同于:first-child:last-child或 :nth-child(1):nth-last-child(1)
E:only-of-type	匹配父元素下使用同种标签的唯一一个子元素，等同于:first-of-type:last-of-type或 :nth-of-type(1):nth-last-of-type(1)
E:not(selector)	匹配不符合当前选择器的任何元素
```
#div:first-child和div:first-of-type的作用和区别
first-child 匹配其父元素的第一个子元素
first-of-type 匹配其父元素下拥有相同标签的第一个元素 
#运行如下代码，解析下输出样式的原因
```
<style>
.item1:first-child{
  color: red;
}
.item1:first-of-type{
  background: blue;
}
</style>
 <div class="ct">
   <p class="item1">aa</p>
   <h3 class="item1">bb</h3>
   <h3 class="item1">ccc</h3>
 </div>
```
p是父元素下第一个子元素，所以字体颜色为红色。
p和第一个h3都是父元素下同一标签的第一个子元素，所以背景色为蓝色。