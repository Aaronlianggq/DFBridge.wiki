## 东福App-JSBridge

引用：http://static.dongfangfuli.com/info/bridge/1.0/prd/app_bridge.min.js

## URL参数替换规则


1 debug模式
在正式包的情况下开启debug模式，只需要在入口url的链接中加入  debug=true  ，
app端只要检测到该字符串，就会开启debug模式

2 无缓存模式
在正式包的情况下开启无缓存模式，只需要在入口url的链接中加入  noCache=true  ，
app端只要检测到该字符串，就会开启无缓存模式模式

3 隐藏标题栏
从app进入H5页面想要隐藏title栏的时候，只需要在入口url的链接中加入  hideTitle=true ，
app端只要检测到该字符串，就会隐藏title

4 参数替换规则
有些参数，需要从url中动态设置，只需要在url中加入固定占位符即可，app根据相关的规则设置数据 
例： http://www.baidu.com/?union=$company&city=$cityId  
<font color="#FF691E">可替换的参数包括</font>    
  
$company会被自动替换成短域名

$accessToken    (登录态) 

$cityId    (当前选择的城市的id) 

$company    （短域名）


