#### 接口说明
```
获取APP版本更新信息
```
#### 请求方式
```
GET
```
#### 请求URL
```
yinxiao-server/app/common/getAppVersion?plat=ios
```
#### 返回正确JSON示例
```
 {
	"msg": "success",
	"code": 0,
	"List": [{
		"size": "19M",//更新大小
		"business": "",
		"must_update": "no",//是否强制, no:不强制,yes:强更
		"description": "1.新增打包下载功能\r\n2.新增B功能\r\n3.修复已知BUG,提升用户体验",//更新日志
		"id": 4,
		"plat": "ios",//平台
		"title": "2.0.0",//版本显示
		"version": 200,//版本号(通过这个对比)
		"add_time": "2018-09-01 18:09:12",//更新时间
		"url": ""//下载地址,安卓使用
	}]
}




