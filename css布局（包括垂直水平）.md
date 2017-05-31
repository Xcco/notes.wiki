[参考资料](http://zh.learnlayout.com/toc.html)
# 新增垂直居中方法
**注意：vertical-align:middle;在伪元素法中添加于子元素，在表格法中添加于父元素。**

**flex法:**父元素添加 display: flex; 子元素添加 margin: auto; 
**margin:auto**实现绝对定位元素的居中
```
.element {
    width: 600px; height: 400px;
    position: absolute; left: 0; top: 0; right: 0; bottom: 0;
    margin: auto;    /* 有了这个就自动居中了 */
}
关键点：
上下左右均0位置定位；
margin: auto
```
**利用calc() 数值计算**
**模拟表格:**父元素添加 display: table-cell; vertical-align: middle;
**绝对定位:**子元素添加 position: absolute; top: 50%; margin-top: -(div height/2)px; 
或者：transform : translate(-50%,-50%);
**利用padding或margin（边距法） 

### 注意 vertical-align本质上是基线调整，父元素设置line-height或者子元素前一个元素vertical-align改变了基线使后面的元素可以居中
利用line-height（行高法）,只针对文字**
**vertical-align:**
```
.box:before{
  content: '';
  display: inline-block;
  height: 100%;
  vertical-align: middle;
}
其后元素再加vertical-align:middle;
```

# display:none

另一个常用的display值是 none 。一些特殊元素的默认 display 值是它，例如 script 。 display:none 通常被 JavaScript 用来在不删除元素的情况下隐藏或显示元素。

它和 visibility 属性不一样。把 display 设置成 none 元素不会占据它本来应该显示的空间，但是设置成 visibility: hidden; 还会占据空间。

# 加分点
每个元素都有一个默认的 display 类型。不过你可以随时随地的重写它！虽然“人为制造”一个行内元素可能看起来很难以理解，不过你可以把有特定语义的元素改成行内元素。常见的例子是：把 li 元素修改成 inline，制作成水平菜单。


![max-width防止水平居中后水平滚动条](http://upload-images.jianshu.io/upload_images/5355448-b77312e256c62325.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

# 将box-sizing: border-box; 作为全局预设

# 清除浮动基本用这个
```
.clearfix {
  overflow: auto;
}
```

![响应式布局](http://upload-images.jianshu.io/upload_images/5355448-4734daa6f749ea3a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
现在我们的布局在移动浏览器上也显示的很棒。这里有一些[同样使用了媒体查询的著名站点](http://mediaqueri.es/)。在[MDN文档](https://developer.mozilla.org/en-US/docs/CSS/Media_queries)中你还可以学到更多有关媒体查询的知识。
额外加分点
使用 [meta viewport](http://dev.opera.com/articles/view/an-introduction-to-meta-viewport-and-viewport/) 之后可以让你的布局在移动浏览器上显示的更好。
# inline-block 布局

你可以使用 inline-block 来布局。有一些事情需要你牢记：

vertical-align 属性会影响到 inline-block 元素，你可能会把它的值设置为 top 。
你需要设置每一列的宽度
如果HTML源代码中元素之间有空格，那么列与列之间会产生空隙
```
nav {
  display: inline-block;
  vertical-align: top;
  width: 25%;
}
.column {
  display: inline-block;
  vertical-align: top;
  width: 75%;
}
<div class="container">
```

# column

这里有一系列新的CSS属性，可以帮助你很轻松的实现文字的多列布局。让我们瞧瞧：
```
.three-column {
  padding: 1em;
  -moz-column-count: 3;
  -moz-column-gap: 1em;
  -webkit-column-count: 3;
  -webkit-column-gap: 1em;
  column-count: 3;
  column-gap: 1em;
}
```
# flexbox [可以用来居中](http://zh.learnlayout.com/flexbox.html)
新的 flexbox
 布局模式被用来重新定义CSS中的布局方式。很遗憾的是最近规范变动过多，导致各个浏览器对它的实现也有所不同。不过我仍旧想要分享一些例子，来让你知道即将发生的改变。这些例子目前只能在支持 flexbox 的 Chrome 浏览器中运行，基于[最新的标准](http://www.w3.org/TR/css3-flexbox/)。
网上有不少过时的 flexbox 资料。 如果你想要了解更多有关 flexbox 的内容，[从这里](http://css-tricks.com/old-flexbox-and-new-flexbox/)学习如何辨别一份资料是否过时。我已经写了一份[关于最新标准的详细文章](http://weblog.bocoup.com/dive-into-flexbox/)。

# [css框架](http://zh.learnlayout.com/frameworks.html)