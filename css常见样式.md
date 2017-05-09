#块级元素和行内元素分别有哪些？动手测试并列出4条以上的特性区别

![块级元素](http://upload-images.jianshu.io/upload_images/5355448-5910a9b641397b9e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![行内元素](http://upload-images.jianshu.io/upload_images/5355448-a003667a086298a7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
参考：
[块级元素-MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Block-level_elements)
[行内元素-MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Inline_elemente)
###区别：
格式：
1.块级元素会另起一行。
2.块级元素可以设定宽高 而行内元素除替换元素外均不可以。
3.块级元素可以设置内边距 行内元素设置纵向内边距无效(会显示但俞其他元素重叠，不会撑开） ，横向内边距有效
内容：
4.行内元素只能包含数据和其他行内元素，
而块级元素可以包含行内元素和其他块级元素。
5.块级元素宽度默认情况下为父元素100% 行内元素为自身宽度

#什么是 CSS 继承? 哪些属性能继承，哪些不能？
###继承属性
当元素的一个 **继承属性 （inherited property** **）**没有指定值时，则取父元素的同属性的 [计算值 computed value](https://developer.mozilla.org/en-US/docs/CSS/computed_value) 。只有文档根元素取该属性的概述中给定的[初始值](https://developer.mozilla.org/en-US/docs/CSS/initial_value)（[initial value](https://developer.mozilla.org/en-US/docs/CSS/initial_value)）（这里的意思应该是在该属性本身的定义中的默认值）。**通配符的权重要大于继承**
###非继承属性
当元素的一个 **非继承属性** (在Mozilla code 里有时称之为 **reset property**  ) 没有指定值时，则取属性的 [初始值initial value](https://developer.mozilla.org/en-US/docs/CSS/initial_value) （该值在该属性的概述里被指定）。
###常见可继承属性
azimuth
border-collapse
border-spacing
caption-side
color
cursor
direction
elevation
empty-cells
font-family
font-size
font-style
font-variant
font-weight
font
letter-spacing
line-height
list-style-image
list-style-position
list-style-type
list-style
orphans
pitch-range
pitch
quotes
richness
speak-header
speak-numeral
speak-punctuation
speak
speech-rate
stress
text-align
text-indent
text-transform
visibility
voice-family
volume
white-space
widows
word-spacing

#如何让块级元素水平居中？如何让行内元素水平居中?
块级元素：
定宽元素使用  margin：0，auto；
不定宽元素：
1.
```
父元素text-align:center;
子元素display：inline-block；
```
2.
```
父元素
  float: left;
  position: relative;
  left: 50%;/*父元素向右边移动宽度的50%*/
子元素
float: left;
  position: relative;
  right: 50%;/*子元素向左边移动宽度的50%*/
```
3.
```
父元素
position: absolute; left: 50%;
子元素
float: left;
  position: relative;
  right: 50%;
```
4.[使用flex布局](http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html)
5.
```
width: fit-content; margin:0 auto;
```

行内元素：父元素使用text-align：center；


#用 CSS 实现一个三角形
思路：width height为0， border给一个较大的宽度，隐去其他三条边
#单行文本溢出加 ...如何实现?
white-space:nowrap;

overflow:hidden;

text-overflow:ellipsis;
#px, em, rem 有什么区别
- px
Pixel）。相对长度单位。像素px是相对于显示器屏幕分辨率而言的
- em
相对长度单位。相对于当前对象内文本的字体尺寸。如当前对行内文本的字体尺寸未被人为设置，则相对于浏览器的默认字体尺寸
- rem
rem为元素设定字体大小时，仍然是相对大小，但相对的只是HTML根元素
#解释下面代码的作用?为什么要加引号? 字体里\5b8b\4f53代表什么?
```
body{
  font: 12px/1.5 tahoma,arial,'Hiragino Sans GB','\5b8b\4f53',sans-serif;
}
```
字体为12px大小1.5em行距 然后是字体类型及其备选字体
字体名称内有空格须加引号
"\5b8b\4f53"是unicode编码 防止utf-8编码不识别
替换方法：打开console
escape("微软雅黑") 把%u换成\
注意点：
1.使用这一简写方式你至少要指定 font-size 和 font-family 属性
2.在缩写时 font-size 与 line-height 中间要加入“/”斜杠

#text-align: center的作用是什么，作用在什么元素上？能让什么元素水平居中
- 使子元素水平居中 作用在块级元素的子元素上 使行内元素居中

#IE 盒模型和W3C盒模型有什么区别?
IE盒模型尺寸以border为边界 w3c盒模型尺寸以content为边界

#*{ box-sizing: border-box;}的作用是什么？
使w3c盒模型计算尺寸方式改为IE盒模型计算尺寸方式
#line-height: 2和line-height: 200%有什么区别?
对于应用元素效果相同，由于存在继承性，对于子元素line-height：2仍为字高2倍，line-height：200%为父元素字高2倍（定值）

#inline-block有什么特性？如何去除缝隙？高度不一样的inline-block元素如何顶端对齐?
1.inline的特性：不占据整行，宽度由内容宽度决定
2.block的特性，能设置宽高，但是有缝隙问题。
是由于两行之间有很多空白字符，浏览器都会当作一个文字。
解决方式：把html写到一起或者将父元素的font-size设置为0，再在inline-block元素上设置自身的font-size,或者两者之间用标注相连。
两个inline-block元素不能对齐的问题是由于inline元素默认是基于baseline对齐的，要手动设置vertical-align为:top
#[关于inline-block布局中的一点bug](https://jscode.me/t/inline-block-bug/1037)

#CSS sprite 是什么?
用ps等将一些小图标集中在一张图片上，然后通过CSS背景定位进行选取所需的部位，这个集成的图片就是雪碧图（或叫精灵图）；
作用：
1.减少加载图片时对服务器请求次数；
2.减少页面的加载时间；

#让一个元素"看不见"有几种方式？有什么区别?
```
1.display:none;不占据位置 不影响布局
2.visibility:hidden;看不见 占据位置
3.opacity:0 看不见 占据位置
4.background-color:rgba(0,0,0,0)背景色透明
```