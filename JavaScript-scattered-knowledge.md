Number(null) // 0
Number(undefined) // NaN
typeof null // "object"
JavaScript的标识名区分大小写  
一下返回boolean值
两元逻辑运算符： && (And)，|| (Or)
前置逻辑运算符： ! (Not)
相等运算符：===，!==，==，!=
比较运算符：>，>=，<，<=  
false
undefined
null
false
0
NaN
""或''（空字符串）

```
 // 注意: showAlert(); 或者 showAlert(param); 在这将无效.
        // 其必须是函数的一个引用/函数名，而不是函数调用
        p.onclick = showAlert;(查一下on事件资料)
```



### mouseenter mouseover区别 
事件绑定父元素 且有子元素时 mouseenter只触发父元素(target) 子元素不再触发 mouseover触发子元素(target)