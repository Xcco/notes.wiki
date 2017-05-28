# this
在全局运行上下文中（在任何函数体外部），this指代全局对象，无论是否在严格模式下  
在严格模式下，this将保持他进入执行环境时的值 函数的this指向undefined  
当以对象里的方法的方式调用函数时，它们的 this 是调用该函数的对象.  
this 的绑定只受最靠近的成员引用的影响 在原型链中的方法也是一致的  
this=xxx.currentTarget 与Target有一点区别 在父子包含型里 target指向作用对象 而this指向initial 即父对象
