转义字符\可以转义很多字符，比如\n表示换行，\t表示制表符，字符\本身也要转义，所以\\表示的字符就是\。转义字符只占据一个字符  
ASCII \x## Unicode \u####  
ES6标准新增了一种多行字符串的表示方法，用反引号 ` ... ` 表示  
string 截取
```

    var str = "hello world";
    var sub1 = str.substr(1, 3); // 第一个是开始位置， 第二个是长度  ell
    var sub2 = str.substring(1, 3); // 第一个是开始位置，第二个是结束位置，长度为第二个－第一个  el
    var sub3 = str.slice(1, 3); // 同上 允许负参
```
pop push slice 等返回值不是需要值时 前面的变量必须是纯变量而非含有函数变量
模版字符串
```
var name = '小明';
var age = 20;
var message = '你好, ' + name + ', 你今年' + age + '岁了!';
var message = `你好, ${name}, 你今年${age}岁了!`;
```
操作字符串
```
var s = 'Hello, world!';
s.length; // 13
s[0]; // 'H'
s[6]; // ' '
s.indexOf('world'); // 返回7
s.indexOf('World'); // 没有找到指定的子串，返回-1
s.substring(0, 5); // 从索引0开始到5（不包括5），返回'hello'
s.substring(7); // 从索引7开始到结束，返回'world'
```
对象的访问属性是通过.操作符完成的 可用['xxx']代替