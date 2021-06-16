## 引用

开发版本： http://static.dongfangfuli.com/info/bridge/1.0/dev/app_bridge.dev.js

生产版本： http://static.dongfangfuli.com/info/bridge/1.0/prd/app_bridge.min.js

## URL参数替换规则

> debug模式
在正式包的情况下开启debug模式，只需要在入口url的链接中加入  debug=true  ，
app端只要检测到该字符串，就会开启debug模式

> 无缓存模式
在正式包的情况下开启无缓存模式，只需要在入口url的链接中加入  noCache=true  ，
app端只要检测到该字符串，就会开启无缓存模式模式

> 隐藏标题栏
从app进入H5页面想要隐藏title栏的时候，只需要在入口url的链接中加入  hideTitle=true ，
app端只要检测到该字符串，就会隐藏title

> 参数替换规则
有些参数，需要从url中动态设置，只需要在url中加入固定占位符即可，app根据相关的规则设置数据 

例：http://www.baidu.com/?union=$company&city=$cityId 

<font color=#cc0000 > 可替换的参数包括 </font>

$company        (短域名 工会)

$accessToken    (登录态) 

$cityId         (当前选择的城市的id) 


## API回调数据结构

```
res = {
  code: '',       //String (必填字段)
  data: {         //Object (选填，回调不同数据)
  
  },
  msg: ''         //String (选填，api提示)
}

code值
'0'     //表示成功 ，否则为失败（（根据msg提示））
'101'   //必填参数为空 
'201'   //app返回的数据格式错误
'301'   //取消 （微信，支付宝支付）

```

## API

### 1. DFWAPP

#### 1.1 appGetAppInfo （获取 app 信息）

参数：无

回调：callback [function(res){}]

```
res = {
  code: '0', //状态码
  data:{
    String appVersionName,          //app版本名
    String appVersionCode,          //app版本号
  }
}

```

使用：dfwAppclass.DFWApp.appGetAppInfo( function(res) {

})

#### 1.2 appBackToHome （退回首页）

参数：无

回调：无

使用：dfwAppclass.DFWApp.appBackToHome()

#### 1.3 appBackToStorehome

参数：无

回调：无   
	
使用：dfwAppclass.DFWApp.appBackToStorehome()

#### 1.4 appGetAuthorizedStatus (获取app相关授权状态)  

参数：param [object]

```
{
    type : 'camera'  //授权类型 （必填）
}
type可选值
    'camera'      相机权限
    'photo'       相册权限
    'microphone'  麦克风
    'location'    定位
```

回调：callback [function(res){}]
```
res = {
  code: '0' //状态码    0表示授权成功，其他授权失败
}
```

使用：
var params = {

'type': 'camera'

}

dfwAppclass.DFWApp.appGetAuthorizedStatus(params, function(respData){

  var code = respData.code

})

#### 1.5 appGoSystemSetting (跳转系统app的设置页) 

参数：无

回调：无   
	
使用：dfwAppclass.DFWApp.appGoSystemSetting()


### 2. DFWFile

#### 2.1 appClearCache（清除缓存）

参数：无

回调：callback [function(res){}]

```
res = {
  code: '0' //状态码
  
}
```

使用：dfwAppclass.DFWFile.appClearCache( function(res){

})


### 3. DFWUtils

#### 3.1 appOpenNewWeb（从新的 webview 打开页面功能）

参数: param [object]
```
{
    url : 'https:xxxx'  //新打开页面 （必填）
}
```

回调：无

使用：

var params = {

    'url'  : 'http://127.0.0.1:5000/test/dfw_app_test.html'

}

dfwAppclass.DFWUtils.appOpenNewWeb(params)


#### 3.2 appFinish（关闭当前页面）

参数：无

回调：无

使用：dfwAppclass.DFWUtils.appFinish()


#### 3.3 appSetPageTitle 修改页面 title）

参数: param [object]
```
{
    title: 'test标题'   //title字符串   必填
}
```

回调：无

使用： var params = {

      'title'  : '设置测试标题'
 }

dfwAppclass.DFWUtils.appSetPageTitle(params)


#### 3.4 appShowPage (唤起 app 页面)

参数：param [object]
```
{
    pageName : ''     //页面名称  必填
    pageData: { }     //参数     可填
}

pageName可选值（区分大小写）
      'city'        //城市选择页
      'user'        //个人中心页
      'userdetail'  //个人详情
      'balance'     //账户余额
      'setting'     //设置页
      'about'       //关于
      'feedback'    //意见反馈
      'welfareSign' //福利签收  app版本>=1.1.0
```

回调：callback [function(res)()]
```
res = {
    code: '0' //状态码
}
```

使用：
var params = {

      'pageName'  : 'city'

}

dfwAppclass.DFWUtils.appShowPage(params,function(respData){

})

#### 3.5 appRelogin (token失效)

参数：params [object]
```
{
    type : ''  //失效类型   "otherPhone"//token被挤掉,"tokenTimeout"//token失效
}
```

参数：无

使用： dfwAppclass.DFWUtils.appRelogin()


#### 3.6 appSetH5Backfunc (h5设置返回事件)

参数：[function]
```
goBackfunc = function() { //无参数
     //your code
}

/*
在当前即将显示时使用
设置返回事件方法，重复设置会覆盖
如果h5设置了返回事件，则app点击返回不做处理（注意：h5页面消失清除掉）
*/

```

使用：

let h5back = function() {

   alert('h5处理返回')

}

dfwAppclass.DFWUtils.appSetH5Backfunc(h5back)


#### 3.7 appRemoveH5Backfunc (删除h5返回事件)

参数：无

回调：无

使用： 

```
dfwAppclass.DFWUtils.appRemoveH5Backfunc()

/*
与appSetH5Backfunc配合使用
在当前页面消失时使用
*
```

#### 3.8 appGoBack  (h5页面回退，如果没有历史记录 回退到app上个页面)

参数：无

回调：无

使用：dfwAppclass.DFWUtils.appGoBack()  //如果想直接回退上个页面 可使用3.2 DFWUtils.appFinish()



