#### 接口说明
```
查询价目表,返回各等级对应的价格,说明,可用时长等
```
#### 请求方式
```
GET
```
#### 请求URL
```
/app/member/priceList?appVersion=app版本号&plat=ios
```
#### 返回正确JSON示例
```
 {
	"msg": "success",
	"buyCount": 0,
	"code": 0,
	"list": [{
		"label_d": "时限30天",//时长说明
		"label_c": "加群加人",//功能标签
		"sell_price": 29,//售价
		"old_price": 29,//原价
		"time_value": 30,//时长
		"combo_desc": "",//
		"sort": 1,
		"label_b": "限时折扣",//显示标签
		"label_a": "季度VIP",//显示标签
		"combo_name": "VIP会员",//
		"vip_desc": "解锁全部群资源#解锁全部个人名片#邀请返现20%#可免费发布资源",//VIP特权介绍,客户端通过#分割字符串成数组处理展示也行
		"frist_price": 29,//首单价格
		"combo_price_id": 9 //价目ID
	}]
}
```

