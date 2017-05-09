[教程](http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html)
厂商前缀标记会附加给 display 属性值，而不是加给 display 属性本身。例如：display : -webkit-flex。

设为Flex布局以后，子元素的float、clear和vertical-align属性将失效
```
.HolyGrail-nav {
  /* 导航放到最左边 */
  order: -1;
}
```
order默认值为0
```
.box{
  display: flex;
}
.box{
  display: inline-flex;
}
.box{
  display: -webkit-flex; /* Safari */
  display: flex;
}
```
```
.box {
  flex-direction: row | row-reverse | column | column-reverse;
}
```
注意当flex以列为方向时，justify-content控制纵向对齐，align-items控制横向对齐
```
.box{
  flex-wrap: nowrap | wrap | wrap-reverse;
}
```
```
.box {
  flex-flow: <flex-direction> || <flex-wrap>;
}
```
```
.box {
  justify-content: flex-start | flex-end | center | space-between | space-around;
}
```
```
.box {
  align-items: flex-start | flex-end | center | baseline | stretch;
}
```
```
.box {
  align-content: flex-start | flex-end | center | space-between | space-around | stretch;
}
```
```
.item {
  order: <integer>;
}
```
flex-grow属性定义项目的放大比例，默认为0，即如果存在剩余空间，也不放大。
flex-shrink属性定义了项目的缩小比例，默认为1，即如果空间不足，该项目将缩小。
```
.item {
  flex-grow: <number>; /* default 0 */
}

.item {
  flex-shrink: <number>; /* default 1 */
}
.item {
  flex-basis: <length> | auto; /* default auto */
}
```
```
.item {
  flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ]
}
```
```
.item {
  align-self: auto | flex-start | flex-end | center | baseline | stretch;
}
```