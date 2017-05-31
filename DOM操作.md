### innerText和innerHTML textContent作用于单个元素，均会写入属性 
innerHTML时要注意，是否需要写入HTML。如果写入的字符串是通过网络拿到了，要注意对字符编码来避免XSS攻击
innerText或textContent属性，这样可以自动对字符串进行HTML编码，保证无法设置任何HTML标签
innerText不返回隐藏元素的文本，而textContent返回所有文本
因为CSS允许font-size这样的名称，但它并非JavaScript有效的属性名，所以需要在JavaScript中改写为驼峰式命名fontSize
# [js修改css](https://shadeofgod.github.io/%E9%80%9A%E8%BF%87javascript%E4%BF%AE%E6%94%B9css%E6%A0%B7%E5%BC%8F%E7%9A%84%E6%96%B9%E5%BC%8F/)

# Element有几个重要属性  

nodeName：元素标签名，还有个类似的tagName  
nodeType：元素类型  
className：类名  
id：元素id  
children：子元素列表（HTMLCollection）  
childNodes：子元素列表（NodeList）  
firstChild：第一个子元素  
lastChild：最后一个子元素  
nextSibling：下一个兄弟元素  
previousSibling：上一个兄弟元素  
parentNode、parentElement：父元素  

# dom对象的innerText和innerHTML有什么区别
innerText是一个可写属性，返回元素内包含的文本内容，在多层次的时候会按照元素由浅到深的顺序拼接其内容  
innerHTML属性作用和innerText类似，但是不是返回元素的文本内容，而是返回元素的HTML结构，在写入的时候也会自动构建DOM  
outerHTML 返回内容还包括本身

#  elem.children和elem.childNodes的区别
elem.children:获取指定元素的子元素列表，包含HTML元素节点。  
elem.childNodes：获取指定元素的子元素列表，包含HTML元素节、文本节点、注释节点。元素节点，nodeType 属性将返回 1。
文本节点，nodeType 属性将返回 3。
# 查询元素有几种常见的方法？ES5的元素选择方法是什么?
1.getElementById()  
返回匹配指定id属性的元素节点。如果没有找到匹配的节 点返回null。  
2.getElementsByClassName()  
返回一个类似数组的HTMLCollection对象，包括了所有class名字符合指定条件的元素，找不到返回一个空的类数组对象，还可以查找带有多个类名的元素，要指定多个类名，只要在参数中用空格分隔类名即可，这个方法不仅可以在document对象上调用，也可以在任何元素节点上调用。  
3.getElementsByTagName()  
返回一个类似数组的HTMLCollection对象，包括所有指定标签的元素，找不到返回一个空的类数组对象，这个方法不仅可以在document对象上调用，也可以在任何元素节点上调用。  
4.getElementsByName()  
用于选择拥有name属性的HTML元素，返回一个类数组的对象（NodeList），找不到返回一个空的类数组对象。方法与 getElementById() 方法相似，但是它查询元素的 name 属性，而不是 id 属性。  
5.querySelector()  
返回匹配指定的CSS选择器的元素节点。如果有多个节点满足匹配条件，则返回第一个匹配的节点。如果没有发现匹配的节点，则返回null。  
6.querySelectorAll()  
返回匹配指定的CSS选择器的所有节点，返回的是类数组的对象（NodeList），querySelectorAll方法的参数，可以是逗号分隔的多个CSS选择器，返回所有匹配其中一个选择器的元素,找不到返回一个空的类数组对象。  
7.elementFromPoint()  
方法返回位于页面指定位置的元素。如果该元素不可返回（比如文本框的滚动条），则返回它的父元素（比如文本框）。如果坐标值无意义（比如负值），则返回null。  
# 如何创建一个元素？如何给元素设置属性？如何删除属性?
* 创建元素：  
createElement() createElement方法用来生成HTML元素节点。  
createTextNode() createTextNode方法用来生成文本节点，参数为所要生成的文本节点的内容。   
createDocumentFragment()createDocumentFragment方法生成一个DocumentFragment对象。
DocumentFragment不属于当前文档，对它的任何改动，都不会引发网页的重新渲染，比直接修改当前文档的DOM有更好的性能表现。
* 复制元素：  
cloneNode() cloneNode()方法用于克隆元素，方法有一个布尔值参数，传入true的时候会深复制，也就是会复制元素及其子元素（IE还会复制其事件），false的时候只复制元素本身
* 设置属性：getAttribute()  
getAttribute()用于获取元素的attribute值  
createAttribute()  
createAttribute()方法生成一个新的属性对象节点，并返回它。  
setAttribute('property', 'value')
* 删除属性：removeAttribute('property')  
romoveAttribute()  
removeAttribute()用于删除元素属性  
element.attributes 通过类操作数组属性element.attributes来实现
# 如何给页面元素添加子元素？如何删除页面元素下的子元素?  
* 修改元素：
appendChild(new) 是在父元素节点的最后添加。  
insertBefore(new,tag) 是在父元素中的目标节点前添加。  
replaceChild() replaceChild()接受两个参数：要插入的元素和要替换的元素  
* 元素删除：
removeChild(tag); 在父元素中删除指定的目标节点元素。  
#  element.classList有哪些方法？如何判断一个元素的 class 列表中是包含某个 class？如何添加一个class？如何删除一个class?
add(class1, class2, ...)在元素中添加一个或多个不存在的类名。  
contains(class)返回布尔值，判断指定的类名是否存在。  
item(index)返回索引值对应的元素类名。从 0 开始，在区间范围外则返回 null。  
remove(class1, class2, ...)移除元素中一个或多个类名。移除不存在的类名，不会报错。  
toggle(class, true|false)在元素中切换类名。  
第一个参数为要在元素中移除的类名，并返回 false。 如果该类名不存在则会在元素中添加类名，并返回 true。 第二个是可选参数，是个布尔值用于设置元素是否强制添加或移除类，不管该类名是否存在。  
# 如何选中如下代码所有的li元素？ 如何选中btn元素？  
document.getElementsByTagName('li')  
document.querySelectorAll('li')  
//选中所有的li元素
document.getElementsByClassName('btn')  
document.querySelectorAll('.btn')  
//选中btn元素





