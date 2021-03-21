#### 接口说明
```
获取用户VIP信息 ,展示在需要显示VIP信息的地方,以及判断权限使用, 能获取到说明有VIP权限
```
#### 请求方式
```
GET
```
#### 请求URL
```
/app/member/myVip?token=登录成功时的token,也可封装到请求头里
```
#### 返回正确JSON示例
```
{
	"msg": "success",
	"code": 0,
	"vip": {
		"combo_name": "VIP会员",
		"level": {
			"send_top": 50,
			"level_name": "年度会员",
			"send_home": 50,
			"level_id": 5,
			"share_money_bili": 0.3,
			"group_down": 15,
			"weight": 5,
			"level_no": "LV5",
			"tools": "all",
			"label_a": "年费"
		},
		"combo_code": "MB_VIP_V1",
		"expire_time": "2020-12-09 VIP到期",
		"mb_id": 14070,
		"add_time": "2020-10-14 16:13:16",
		"level_no": "LV5"
	}
}

```
