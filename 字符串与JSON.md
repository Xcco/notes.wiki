#[JSON](http://javascript.ruanyifeng.com/stdlib/json.html)
# 使用数组拼接出如下字符串
```
var prod = {
    name: '女装',
    styles: ['短款', '冬季', '春装']
};
function getTpl(data){
var dl='<dl class="product">';
    dl+=" <dt>"+data.name+"</dt>"
for (i=0;i<data.styles.length;i++)
    dl+=" <dd>"+data.styles[i]+"</dd>";
    dl+="</dl>"
return dl
};
var result = getTpl(prod);
console.log(result)
```
# 写出两种以上声明多行字符串的方法
1.可以在每一行的尾部使用反斜杠 注意，反斜杠的后面必须是换行符，而不能有其他字符（比如空格），否则会报错。
```
var longString = "Long \
long \
long \
string";

longString
// "Long long long string"
```
2.连接运算符（+）可以连接多个单行字符串，用来模拟多行字符串。
```
var longString = 'Long '
  + 'long '
  + 'long '
  + 'string';
```
# 补全如下代码,让输出结果为字符串: hello\\饥人谷
```
var str = 'hello\\\\饥人谷'
console.log(str)
```
# 以下代码输出什么?为什么
```
var str = '\x##jirengu\nruoyu'
console.log(str.length)
//13 转义字符只占据一个字符
```
# 写一个回文验证函数
```
function isReverse(str) {
  return(str===str.split('').reverse().join(''))
}
```

写一个函数，统计字符串里出现出现频率最多的字符
```
function isMost(str) {
  var se={};
  for(i=0;i<str.length;i++){
    if (se[str[i]]){
      se[str[i]]++;
    }
    else {
      se[str[i]]=1;
    }
  }
    var number=0;
    var letter;
    for(key in se){
      if (se[key]>number){
        number=se[key];
        letter=key;
      }
    }
    return letter+","+number;
  }
```
# 写一个camelize函数，把my-short-string形式的字符串转化成myShortString形式的字符串
```
function camelize(str){
  var letter=str.split('-')
  var up=[]
  for(var i=1;i<letter.length;i++){
    up.push(letter[i][0].toUpperCase()+letter[i].slice(1));
  }
  return up.join('');
}
```
# 写一个 ucFirst函数，返回第一个字母为大写的字符 
```
function camelize(str){
  var letter=str.split('')
  var ls=letter.slice(1)
  ls.unshift(letter[0].toUpperCase())
  return ls.join('')
}
```
# 写一个函数truncate(str, maxlength), 如果str的长度大于maxlength，会把str截断到maxlength长，并加上...
```
function truncate(str,maxlength){
  if (str.length<=maxlength){
    return str
  }
  else{
    return(str.slice(0,maxlength)+"...")
  }
}
```
# 什么是 json？什么是 json 语言？JSON 语言如何表示对象？window.JSON 是什么？如何把JSON 格式的字符串转换为 JS 对象？如何把 JS对象转换为 JSON 格式的字符串?
### JSON格式（JavaScript Object Notation的缩写）是一种用于数据交换的文本格式，2001年由Douglas Crockford提出，目的是取代繁琐笨重的XML格式。
相比XML格式，JSON格式有两个显著的优点：书写简单，一目了然；符合JavaScript原生语法，可以由解释引擎直接处理，不用另外添加解析代码。所以，JSON迅速被接受，已经成为各大网站交换数据的标准格式，并被写入ECMAScript 5，成为标准的一部分。
简单说，每个JSON对象，就是一个值。要么是简单类型的值，要么是复合类型的值，但是只能是一个值，不能是两个或更多的值。这就是说，每个JSON文档只能包含一个值。
JSON对值的类型和格式有严格的规定。
### JSON对象,其实就是JSON的值，基本要符合以下规则.
* 复合类型的值只能是数组或对象，不能是函数、正则表达式对象、日期对象。
* 简单类型的值只有四种：字符串、数值（必须以十进制表示）、布尔值和null（不能使用NaN, Infinity, -Infinity和undefined）。
* 字符串必须使用双引号表示，不能使用单引号。
* 对象的键名必须放在双引号里面。
* 数组或对象最后一个成员的后面，不能加逗号
### window.JSON
用于判断浏览器是否兼容JSON的用法，例如IE8版本以上才内置支持JSON.parse方法，对此常见这样的写法：
```
if(window.JOSN){
   jsonObj2 = JSON.parse(json);
}else{
}
```
### 什么是 json 对象字面量?
对象字面量其实就是一种简单的描述以及声明方式，如: var count = { "one": 1, "two": 2, "three": 3 }, 因为本身json就是JavaScript语法集的一种，所以json字面量就是用json格式的JavaScript对象字面量
### JSON格式的字符串与对象相互转换
JSON.stringify(str) JSON.parse(JSON.stringify(str))