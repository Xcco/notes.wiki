# 节点(7种）
* Document：整个文档树的顶层节点
* DocumentType：doctype标签（比如<!DOCTYPE html>）
* Element：网页的各种HTML标签（比如<body>、<a>等）
* Attribute：网页元素的属性（比如class="right"）
* Text：标签之间或标签包含的文本
* Comment：注释
* DocumentFragment：文档的片段

# 节点树
最顶层的节点就是document节点，它代表了整个文档。文档里面最高一层的HTML标签，一般是<html>，它构成树结构的**根节点**（root node），其他HTML标签节点都是它的下级。
* 父节点关系（parentNode）：直接的那个上级节点
* 子节点关系（childNodes）：直接的下级节点  包括firstChild（第一个子节点）和lastChild（最后一个子节点）
* 同级节点关系（sibling）：拥有同一个父节点的节点  包括nextSibling（紧邻在后的那个同级节点）和previousSibling（紧邻在前的那个同级节点）属性
### Node.nodeName，Node.nodeType
nodeName属性返回节点的名称，nodeType属性返回节点类型的常数值。
# Node.nodeValue
* Node.nodeValue属性返回一个字符串，表示当前节点本身的文本值，该属性可读写。  
* 只有Text节点、Comment节点、XML文档的CDATA节点有效
* nodeValue，是节点的值，value是获取input标签value的值
[nodeValue innerHTML textContent innerText 区别](https://stackoverflow.com/questions/21311299/nodevalue-vs-innerhtml-and-textcontent-how-to-choose)
# Node.textContent
Node.textContent属性返回当前节点和它的所有后代节点的文本内容。
```
// HTML代码为
// <div id="divA">This is <span>some</span> text</div>

document.getElementById('divA').textContent
// This is some text
```
- textContent属性自动忽略当前节点内部的HTML标签，返回所有文本内容。
- 可读写
- 自动对HTML标签转义。这很适合用于用户提供的内容。（即标签也当做文本处理）
- document节点和doctype节点的textContent属性为null 读取整个文档的内容，可以使用document.documentElement.textContent
### Node.baseURI
Node.baseURI属性返回一个字符串，表示当前网页的绝对路径。如果无法取到这个值，则返回null
- 只读
- 该属性的值一般由当前网址的URL（即window.location属性）决定，但是可以使用HTML的<base>标签，改变该属性的值。
### Node.ownerDocument
Node.ownerDocument属性返回当前节点所在的顶层文档对象，即document对象。（有时区分iframe及其他框架）
# Node.nextSibling
Node.nextSibling属性返回紧跟在当前节点后面的第一个同级节点。如果当前节点后面没有同级节点，则返回null。
- 该属性还包括文本节点和评论节点。因此如果当前节点后面有空格，该属性会返回一个文本节点，内容为空格。
# Node.previousSibling
previousSibling属性返回当前节点前面的、距离最近的一个同级节点。如果当前节点前面没有同级节点，则返回null。
- 对于当前节点前面有空格，则previousSibling属性会返回一个内容为空格的文本节点。
# Node.parentNode
parentNode属性返回当前节点的父节点。对于一个节点来说，它的父节点只可能是三种类型：element节点、document节点和documentfragment节点。
- 对于document节点和documentfragment节点，它们的父节点都是null。
# Node.parentElement
parentElement属性返回当前节点的父Element节点。如果当前节点没有父节点，或者父节点类型不是Element节点，则返回null。
# Node.childNodes
childNodes属性返回一个NodeList集合，成员包括当前节点的所有子节点。
- 除了HTML元素节点，该属性返回的还包括Text节点和Comment节点。
- 如果当前节点不包括任何子节点，则返回一个空的NodeList集合。
- 由于NodeList对象是一个动态集合，一旦子节点发生变化，立刻会反映在返回结果之中。
# Node.firstChild，Node.lastChild
返回当前节点的第一个（最后一个）子节点
- 除了HTML元素子节点，还可能是文本节点或评论节点。
# Node.appendChild()
Node.appendChild方法接受一个节点对象作为参数，将其作为最后一个子节点，插入当前节点。
- 如果参数节点是DOM中已经存在的节点，appendChild方法会将其从原来的位置，移动到新位置。
# Node.hasChildNodes()
Node.hasChildNodes方法返回一个布尔值，表示当前节点是否有子节点。
# Node.cloneNode()
Node.cloneNode方法用于克隆一个节点。它接受一个布尔值作为参数，表示是否同时克隆子节点，默认是false，即不克隆子节点。
- 克隆一个节点，会拷贝该节点的所有属性，但是会丧失addEventListener方法和on-属性（即node.onclick = fn），添加在这个节点上的事件回调函数。
- 克隆一个节点之后，DOM树有可能出现两个有相同ID属性（即id="xxx"）的HTML元素，这时应该修改其中一个HTML元素的ID属性。
# Node.insertBefore()
Node.insertBefore方法用于将某个节点插入当前节点的指定位置。它接受两个参数，第一个参数是所要插入的节点，第二个参数是当前节点的一个子节点，新的节点将插在这个节点的前面。该方法返回被插入的新节点。
```
ul.insertBefore(li, ul.firstChild);
```
- ### 如果insertBefore方法的第二个参数为null，则新节点将插在当前节点的最后位置，即变成最后一个子节点。类似于insertEnd
- ### 由于不存在insertAfter方法，如果要插在当前节点的某个子节点后面，可以用insertBefore方法结合nextSibling属性模拟。
# Node.removeChild()
Node.removeChild方法接受一个子节点作为参数，用于从当前节点移除该子节点。它返回被移除的子节点。
- 这个方法是在父节点上调用的，不是在被移除的节点上调用的。
- 被移除的节点依然存在于内存之中，但不再是DOM的一部分。所以，一个节点移除以后，依然可以使用它，比如插入到另一个节点下面。
```
var divA = document.getElementById('A');
divA.parentNode.removeChild(divA);
```
```
//移除所有子节点
var element = document.getElementById('top');
while (element.firstChild) {
  element.removeChild(element.firstChild);
}
```
# Node.replaceChild()
Node.replaceChild方法用于将一个新的节点，替换当前节点的某一个子节点。它接受两个参数，第一个参数是用来替换的新节点，第二个参数将要被替换走的子节点。它返回被替换走的那个节点。
```
replacedNode = parentNode.replaceChild(newChild, oldChild);
```
# Node.contains()
Node.contains方法接受一个节点作为参数，返回一个布尔值，表示参数节点是否为当前节点的后代节点。
- 如果将当前节点传入contains方法，会返回true。虽然从意义上说，一个节点不应该包含自身。
```
document.body.contains(node)
```
# Node.compareDocumentPosition()
compareDocumentPosition方法的用法，与contains方法完全一致，返回一个7个比特位的二进制值，表示参数节点与当前节点的关系。
- 由于compareDocumentPosition返回值的含义，定义在每一个比特位上，所以如果要检查某一种特定的含义，就需要使用比特位运算符。 
# Node.isEqualNode()
isEqualNode方法返回一个布尔值，用于检查两个节点是否相等。所谓相等的节点，指的是两个节点的类型相同、属性相同、子节点相同。
# Node.normalize()
normailize方法用于清理当前节点内部的所有Text节点。它会去除空的文本节点，并且将毗邻的文本节点合并成一个。
- 该方法是Text.splitText的逆方法
# NodeList对象
节点都是单个对象，有时会需要一种数据结构，能够容纳多个节点。DOM提供两种集合对象，用于实现这种节点的集合：NodeList和HTMLCollection。
- NodeList实例对象是一个类似数组的对象，它的成员是节点对象。Node.childNodes、document.querySelectorAll()返回的都是NodeList实例对象。
- Node.childNodes返回的是一个动态集合。document.querySelectorAll方法返回的是一个静态集合。
- NodeList接口实例对象提供length属性和数字索引,但是它本身并不是数组，不能使用pop或push之类数组特有的方法。
- 遍历NodeList实例对象的首选方法，是使用for循环。不要使用for...in循环去遍历NodeList实例对象，因为for...in循环会将非数字索引的length属性和下面要讲到的item方法，也遍历进去，而且不保证各个成员遍历的顺序。ES6新增的for...of循环，也可以正确遍历NodeList实例对象。
- 所有类似数组的对象，都可以使用方括号运算符取出成员，所以一般情况下，都是使用下面的写法，而不使用item方法。

（NodeList实例对象的item方法，接受一个数字索引作为参数，返回该索引对应的成员。如果取不到成员，或者索引不合法，则返回null。）
#类（伪）数组使用数组方法
```
var domNodes = Array.prototype.slice.call(document.getElementsByTagName("*"));
```
NodeList对象都属于伪数组。不能应用 Array下的 push , pop 等方法。  
但是我们能通过 Array.prototype.slice.call 转换为真正的数组的带有 length 属性的对象，这样 domNodes 就可以应用 Array 下的所有方法了。
# HTMLCollection对象
HTMLCollection实例对象与NodeList实例对象类似，也是节点的集合，返回一个类似数组的对象。document.links、docuement.forms、document.images等属性，返回的都是HTMLCollection实例对象。  
下面的每个项目（以及它们指定的属性）都返回 HTMLCollection：
* Document (images, applets, links, forms, anchors)
* form (elements)
* map (areas)
* select (options)
* table (rows, tBodies)
* tableSection (rows)
* row (cells)
##### HTMLCollection与NodeList的区别有以下几点。
1. HTMLCollection实例对象的成员只能是Element节点，NodeList实例对象的成员可以包含其他节点。

2. HTMLCollection实例对象都是动态集合，节点的变化会实时反映在集合中。NodeList实例对象可以是静态集合。

3. HTMLCollection实例对象可以用id属性或name属性引用节点元素，NodeList只能使用数字索引引用。
# ParentNode接口
ParentNode接口用于获取Element子节点。Element节点、Document节点和DocumentFragment节点，部署了ParentNode接口。凡是这三类节点，都具有以下四个属性，用于获取Element子节点。
1. children属性返回一个动态的HTMLCollection集合，由当前节点的所有Element子节点组成。
2. firstElementChild属性返回当前节点的第一个Element子节点，如果不存在任何Element子节点，则返回null。
3. lastElementChild属性返回当前节点的最后一个Element子节点，如果不存在任何Element子节点，则返回null。
4. childElementCount属性返回当前节点的所有Element子节点的数目。
# ChildNode 接口
ChildNode接口用于处理子节点（包含但不限于Element子节点）。Element节点、DocumentType节点和CharacterData接口，部署了ChildNode接口。凡是这三类节点（接口），都可以使用下面四个方法。**下列方法均作用于本身**
1. remove方法用于移除当前节点。
```
el.remove()
```
上面方法在DOM中移除了el节点。注意，调用这个方法的节点，是被移除的节点本身，而不是它的父节点。
2. before()
3. after()
4. replaceWith()

