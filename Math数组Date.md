### date 使用前必须先用new Date()构造 函数后面()不要忘！！！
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
arr=[1,2]
//push
function myPush(arr){
arr.splice(arr.length,0,"str")
return arr.length
}
//pop
function myPop(arr){
var left=arr[arr.length-1]
arr.splice(-1,1)
return left
}
//unshift
function myUnshift(arr){
arr.splice(0,0,"str")
return arr.length

//shift
function myShfit(arr){
var left=arr[1]
arr.splice(0,1)
return left
```
# 写一个函数，操作数组，数组中的每一项变为原来的平方，在原数组上操作
```
function squareArr(arr){
for(var i=0;i<arr.length;i++){
arr[i]=arr[i]*arr[i]
}
return arr[i]
}
var arr = [2, 4, 6]
squareArr(arr)
console.log(arr)
```
# 写一个函数，操作数组，返回一个新数组，新数组中只包含正数，原数组不变
```
function filterPositive(arr){
  var newArr=[];
  for(var i=0;i<arr.length;i++){
    if (typeof arr[i] === "number" && arr[i]>0){
      newArr.push(arr[i]);
}
}
return newArr;
}
var arr = [3, -1,  2,  '饥人谷', true]
var newArr = filterPositive(arr)
console.log(newArr)
console.log(arr)
```
# 写一个函数getChIntv，获取从当前时间到指定日期的间隔时间
```
function getChIntv(time){
var miseconds=Math.abs(new Date(time).getTime()-Date.now())
var days=parseInt(miseconds/86400000)
var hours=parseInt(miseconds%86400000/3600000)
var minutes=parseInt((miseconds-(86400000*days)-(3600000*hours))/60000)
var seconds=parseInt((miseconds-(86400000*days)-(3600000*hours)-(minutes*60000))/1000)
return (days+"天"+hours+"小时"+minutes+"分钟"+seconds+"秒")
}
var str = getChIntv("2017-05-21");
console.log(str);
```
# 把hh-mm-dd格式数字日期改成中文日期
```
function getChsDate(time){
arr=time.split("-")
nuYear=arr[0]
numonth=arr[1]
nuday=arr[2]
dict=["零","一","二","三","四","五","六","七","八","九","十","十一","十二","十三","十四","十五","十六","十七","十八","十九","二十","二十一","二十二","二十三","二十四","二十五","二十六","二十七","二十八","二十九","三十","三十一"]
year=dict[nuYear[0]]+dict[nuYear[1]]+dict[nuYear[2]]+dict[nuYear[3]]
month=dict[parseInt(numonth)]
day=dict[parseInt(nuday)]
return (year+"年"+month+"月"+day+"日")
}
```
# 写一个函数，参数为时间对象毫秒数的字符串格式，返回值为字符串。假设参数为时间对象毫秒数t，根据t的时间分别返回如下字符串:

* 刚刚（ t 距当前时间不到1分钟时间间隔）
* 3分钟前 (t距当前时间大于等于1分钟，小于1小时)
* 8小时前 (t 距离当前时间大于等于1小时，小于24小时)
* 3天前 (t 距离当前时间大于等于24小时，小于30天)
* 2个月前 (t 距离当前时间大于等于30天小于12个月)
* 8年前 (t 距离当前时间大于等于12个月)
```
function friendlyDate(time){
gap=Math.abs(time-Date.now())
if (gap<60000){
return "刚刚"
}
else if (gap<3600000){
return "3分钟前"
}
else if (gap<86400000*30){
return "8小时前"
}
else if (gap<86400000*30*12){
return "3天前"
}
else {
return "8年前"
}
}
```



