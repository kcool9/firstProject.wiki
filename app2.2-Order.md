# 信省通道确认提交订单第一步 APP2.2
**URL:** http://192.168.2.105:7009/api/order/submitOrderOne

**Type:** post

**Content-Type:** application/json; charset=utf-8

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|租机编号|true
couponId|string|优惠券id串如果多个按逗号隔开|false
couponAmount|string|优惠券金额 按，隔开|false
remark|string|备注|false
prov|string|省份|true
city|string|城市|true
area|string|地区|true
address|string|详细地址|true
phoneNum|string|手机号码|true
realName|string|收件人|true


**Request-example:**
```
{
	"rentRecordNo":"tafpnl",
	"couponId":"0p1yfn",
	"couponAmount":"ldpqgh",
	"remark":"442moz",
	"prov":"b5bhny",
	"city":"p5j59e",
	"area":"q235r7",
	"address":"Apt. 304 冯中心48184号， 南林市， 川 052732",
	"phoneNum":"2os7lm",
	"realName":"弘文.陆"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|默认操作成功时的错误码(0)
DEF_ERRMSG_SUCCESS|string|默认操作成功时的返回消息
errCode|int|响应代码
errMsg|string|接口响应信息
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":302,
	"DEF_ERRMSG_SUCCESS":"g7zi3x",
	"errCode":00000,
	"errMsg":"0m8y4i",
	"data":"tpuaru"
}
```

