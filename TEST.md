# 白领贷APP对接H5文档


[TOC]

## 更新日志
* 2016-12-23  
	增加 “camera” 的参数类型
* 2016-12-20  
	增加 “执行左上角返回按键功能” 的jsbridge

## 各页面地址
* 根目录  
	STB: https://m.stb.nonobank.com/bld/app/dejversion2/  
	SIT: https://m.sit.nonobank.com/bld/app/dejversion2/  
	PRE: https://m.pre.nonobank.com/bld/app/dejversion2/  
	PRD: https://m.nonobank.com/bld/app/dejversion2/  

* 地址(每个页面都应包含常规必须参数)  
	借款意愿：根目录/borrow.html  
	学历身份验证：根目录/identityCheck.html  
	授信目录：根目录/creditMenu.html  
	学信认证：根目录/xxm.html  
	学信认证等待审核：根目录/xxm.html?waitting=1  
	审核状态：根目录/state.html  
	借款进度：根目录/borrowProgress.html  
	帮助中心：根目录/helpCenter.html  
	关于借款流程：根目录/aboutBorrowProgress.html  
	关于名校贷：根目录/aboutMxd.html  
	关于还款流程：根目录/aboutRepaymentProgress.html  
	隐私条款：根目录/agreementPrivate.html  
	还款须知：根目录/agreementRepayment.html  
	服务协议：根目录/agreementService.html  
	系统维护中：根目录/building.html  
	升级APP：根目录/upgradeApp.html  
	校园大使 – 呼朋唤友：根目录/schoolAmbassador.html?phone=13700000001  
	校园大使 – 我的好友：根目录/schoolAmbassadorFriends.html  
	校园大使 – 分享微信落地页：根目录/schoolAmbassadorInvite.html  

## URL参数  
* 常规必须参数  
	appVersion：当前APP版本号，格式举例：ios_1.4.0，android_1.4.1  
	sid：用户sessionId  
	terminal：终端类型  

* 常规非必须参数（根据页面情况给予）  
	phone,phoneNum：用户的手机号码  
	invitecode：来源用户的邀请码  
	am_id：渠道id  
	approach,approach2,approach3：渠道附加名称  

* 调试用参数  
	clear：清除临时和本地存档（记录账号等信息）  
	localtest：在浏览器下测试时，绕过jsBridge的开关  
	mock：是否开启本地接口mock  


## jsBridge文档
### 最后一个版本新增部分 
#### 执行左上角返回按键功能
	类型:call
	消息名称：runLeftTopMenu
	消息参数：{type:"index"}//index:去首页,back:go back
	返回：{}

#### 调用摄像头拍照
	消息名称:camera
	消息参数：{
		type:rear==后置摄像头,front==前置摄像头,
		mode:1,//1==只能拍摄 2==只能选择 3==两者都可以
		name:'cidFront'
		//cidFront==身份证正面，cidBack==身份证背面,self==本人持证照
		//siInfo==社保信息，siInfoThreeMonth==3个月社保
		//gjjInfo==公积金信息，gjjInfoThreeMonth==3个月公积金信息
		//alipay==支付宝认证，onlineShopping==网购交易，order==成功订单页面
	}
	返回：无

#### 埋点
	消息名称:buriedPoint
	消息参数：{
		log:{}//日志内容
	}
	返回：无

#### 预览图片
	消息名称:showBigImage
	消息参数：{
		data:''//图片数据，urlencode后的BASE64字符串，拿到后需要decode
		name:'cidFront'
		//cidFront==身份证正面，cidBack==身份证背面,self==本人持证照
		//siInfo==社保信息，siInfoThreeMonth==3个月社保
		//gjjInfo==公积金信息，gjjInfoThreeMonth==3个月公积金信息
		//alipay==支付宝认证，onlineShopping==网购交易，order==成功订单页面
	}
	返回：无


### 校园大使页面
#### 分享
	消息名称:wxShare
	消息参数：{
		title:标题文案
		content:文本文案
		icon:ICON的URL
		url:分享的URL
	}
	返回：无





#### 设置右上角菜单
	消息名称:setMenuRightBtn
	消息参数：{
		title:标题文案,
		type:1==直接跳URL，2==跳原生页面
		url:
		ios:
		android:

	}
	返回：无

### 常规
#### 选择省份控件
	消息名称:area
	消息参数：无
	返回：{"area":"上海市---上海市---杨浦区"}

#### 通讯录
	类型:call
	消息名称：directory
	消息参数：无
	返回：{"name":"姓名","phoneNum":"1370002222"}

#### 设置返回按键功能
	类型：call
	消息名称：setBackBtn
	消息参数：{"type":"0"}   
	       0：返回主页  1：允许返回  2：隐藏  3:当用户点击返回的时候，回调回来
	返回：{"param":"预留"}


#### 获取用户拍摄的照片
	类型:call
	消息名称：camera
	消息参数：image
	返回：base64字符串

#### 芝麻信用
	类型：send
	消息名称：zhima
	消息参数：
	返回：{"result":"1"} 1:设置成功 0：设置失败

#### 视频认证
	类型:call
	消息名称：video
	消息参数：{"boId":"123"}
	返回：{"result":"1"} 1:设置成功 0：设置失败

#### 重新登录
	类型:call
	消息名称：relogin
	消息参数：无
	返回：无

#### 进入了某个页面
	类型:call
	消息名称：openui
	消息参数：{name:'页面名字'}  页面名字：contactsInfo通讯录，cashCard我的现金券，question意见反馈
	返回：无

#### 关闭了某个页面
	类型:call
	消息名称：closeui
	消息参数：{name:'页面名字'}  页面名字: creditMenu 用户信用评级页面
	返回：无


#### 退出webview返回到上一页
	类型:call
	消息名称：closewebivew
	消息参数：
	返回：无

#### 单独开一个webview打开URL
	类型:call
	消息名称：openURL
	消息参数：{url:"http://www.baidu.com"}
	返回：无

#### 设置TITLE
	类型:call
	消息名称：setTitle
	消息参数：{title:”名称”}
	返回：无

#### 埋点
	类型:call
	消息名称：trackEvent
	消息参数：{param1:'事件ID',param2:'中文名称'}
	返回：无
