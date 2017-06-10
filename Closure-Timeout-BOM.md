window.name属性用于设置当前浏览器窗口的名字。它有一个特点，就是浏览器刷新后，该属性保持不变。
###习题  
闭包累加
```
 function a(){
     var num=0;
     return function(){
     num++;
     return num;
}
}

   var b=a();      //获得函数 

   alert(b());  //1     //调用匿名函数 
   alert(b());  //2      //第二次调用匿名函数，实现累加
```
下面的代码输出多少？修改代码让 fnArr[i]() 输出 i。使用 两种以上的方法
```
    var fnArr = [];
    for (var i = 0; i < 10; i ++) {
        fnArr[i] =  function(){
    	    return i;
        };
    }
    console.log( fnArr[3]() );
//输出 10
//方案1
    var fnArr = [];
    for (var i = 0; i < 10; i ++) {
        function(i){
          fnArr[i] =  function(){
    	    return i;
          }
        }(i)
    }
//方案2
 var fnArr = [];
for(var i=0;i<10;i++){
  fnArr[i] = function(i){

    return function(){
      return i;
    }
  }(i);
}
```
```
 var Car = (function(){
    var speed = 0;
    function setSpeed(s){
        speed = s
    }
    function getSpeed(){
        return speed
    }
    function decelerate(){
      if(speed=0){
        return "stop"
      }
      speed-=10
      return speed
    }
    function accelerate(s){
      speed+=10
      return speed
    }
    function getStatus(){
      return (speed>0 ? "running":"stop")
    }
    return {
       setSpeed: setSpeed,
       getSpeed: getSpeed,
       accelerate: accelerate,
       getStatus:getStatus,
       decelerate:decelerate
    }
  
 })()
```
