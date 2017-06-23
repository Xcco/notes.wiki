# this
- 在全局运行上下文中（在任何函数体外部），this指代全局对象，无论是否在严格模式下  
- 在严格模式下，this将保持他进入执行环境时的值 函数的this指向undefined  
- 当以对象里的方法的方式调用函数时，它们的 this 是调用该函数的对象.  
- this 的绑定只受最靠近的成员引用的影响 在原型链中的方法也是一致的  
- this=xxx.currentTarget 与Target有一点区别 在父子包含型里 target指向作用对象 而this指向initial 即父对象
- this永远指向的是最后调用它的对象

- 情况一：纯粹的函数调用  
这是函数的最通常用法，属于全局性调用，因此this就代表全局对象Global。
- 情况二：作为对象方法的调用  
函数还可以作为某个对象的方法调用，这时this就指这个上级对象。
- 情况三 作为构造函数调用  
所谓构造函数，就是通过这个函数生成一个新对象（object）。这时，this就指这个新对象。
- 情况四 apply调用  
apply()是函数对象的一个方法，它的作用是改变函数的调用对象，它的第一个参数就表示改变后的调用这个函数的对象。因此，this指的就是这第一个参数。
# 例题
```

　var name = "The Window";
　　var object = {
　　　　name : "My Object",
　　　　getNameFunc : function(){
　　　　　　return this.name;
　　　　}
　　};
　　alert(object.getNameFunc())//My Object 此处是对象的方法 object.getNameFunc

　var name = "The Window";
　　var object = {
　　　　name : "My Object",
　　　　getNameFunc : function(){
　　　　　　return function(){
　　　　　　　　return this.name;
　　　　　　};
　　　　}
　　};
　　alert(object.getNameFunc()());//The Window  this的指向在函数创建的时候是决定不了的，在调用的时候才能决定，谁调用的就指向谁 

　var name = "The Window";
　　var object = {
　　　　name : "My Object",
　　　　getNameFunc : function(){
　　　　　　var that = this;
　　　　　　return function(){
　　　　　　　　return that.name;
　　　　　　};
　　　　}
　　};
　　alert(object.getNameFunc()());//My Object 闭包
```
# new
- 在创建变量时，对于布尔、数值、字符串、null和undefined这个五个原始值类型来说，原始类型优于封装对象
```
var s = new String('hello');
typeof 'hello'; // string
typeof s; // object
```