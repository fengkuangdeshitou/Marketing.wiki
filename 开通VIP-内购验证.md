
#### 接口说明
```
苹果支付,客户端支付成功后, 调用此接口验证支付成功逻辑
```
#### 请求方式
```
POST
```
#### 请求URL
```
/app/pay/applyPayNotify
```
#### 请求参数示例
```
{
	"transactionReceipt": "支付成功后的凭证",
	"comboPriceId": "用户勾选的价目ID",
	"productId": "苹果套装ID"
}
```
 
#### 返回正确JSON示例
```
{
	"msg": "支付成功",
	"code": 0,
	 
}
```

