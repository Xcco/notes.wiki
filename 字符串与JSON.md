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