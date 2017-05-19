# 写一个函数，返回从min到max之间的 随机整数，包括min不包括max 
```
function random(min,max){
  return (min+Math.floor(Math.random()*(max-min)))
}
```
# 写一个函数，返回从min都max之间的 随机整数，包括min包括max 
```
function random(min,max){
  return (min+Math.floor(Math.random()*(max+1-min)))
}
```
# 写一个函数，生成一个长度为 n 的随机字符串，字符串字符的取值范围包括0到9，a到 z，A到Z
```
function getRandStr(len){
  var str="0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
  var new_str=""
  for (var i=0;i<len;i++){
    var num=Math.floor(Math.random()*62);
    new_str=new_str+str[num]
  }
  return new_str
}
```
# 写一个函数，生成一个随机 IP 地址，一个合法的 IP 地址为 0.0.0.0~255.255.255.255
```
function getRandIP(){
  var arr=[]
  for (var i=0;i<4;i++)
  arr[i]=Math.floor(Math.random()*256)
  return arr.join(".")
}
var ip = getRandIP()
console.log(ip)
```
# 写一个函数，生成一个随机颜色字符串，合法的颜色为#000000~ #ffffff
```
function getRandColor(){
  var color="#"
  var num="0123456789abcdef"
  for (var i=0;i<6;i++){
    color=color+num[Math.floor(Math.random()*16)];
  }
  return color
}
var color = getRandColor()
console.log(color)
```
# 数组方法里push、pop、shift、unshift、join、splice分别是什么作用？用 splice函数分别实现push、pop、shift、unshift方法
[数组](http://www.liaoxuefeng.com/wiki/001434446689867b27157e896e74d51a89c25cc8b43bdb3000/00143449921138898cdeb7fc2214dc08c6c67827758cd2f000)
```

