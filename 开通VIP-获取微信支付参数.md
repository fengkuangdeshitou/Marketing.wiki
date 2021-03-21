#### 接口说明
```
微信支付-获取预付单 ,返回唤起微信支付SDK需要的参数
```
#### 请求方式
```
GET
```
#### 请求URL
```
/app/appPay/wxGetPreyId?comboPriceId=价目ID
```

#### 返回正确JSON示例
```
{
	"msg": "success",
	"result": { //唤起微信支付SDK需要的参数
		"package": "Sign=WXPay",
		"appid": "wxba76d7b377a82a8d",
		"sign": "720FD58E724705D92FF0097D260D6A5E",
		"result_code": "SUCCESS",
		"partnerid": "1401643502",
		"prepayid": "wx08214937933055372969e1674995c10000",
		"noncestr": "mMIL51Q2oi42hZKQ",
		"timestamp": "1604843377"
	},
	"code": 0
}
```
 