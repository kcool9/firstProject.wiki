# 小程序
## 查询订单列表
**URL:** http://localhost:8080/applet/queryRentRecordList

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
currPage|int|No comments found.|false
pageSize|int|No comments found.|false
startIndex|int|No comments found.|false
endIndex|int|No comments found.|false
rentRecordNo|string|No comments found.|false
userId|number|No comments found.|false
realName|string|No comments found.|false
idNo|string|No comments found.|false
phoneNum|string|No comments found.|false
snCode|string|No comments found.|false
imei|string|No comments found.|false
returnLogisticsNo|string|No comments found.|false
startApplyTime|string|No comments found.|false
endApplyTime|string|No comments found.|false
signStartTime|string|No comments found.|false
signEndTime|string|No comments found.|false
state|int|No comments found.|false
productType|int|No comments found.|false
materielClassId|int|No comments found.|false
productTypes|array|No comments found|false
stateList|array|No comments found|false
orderBy|array|No comments found|false
notZero|int|No comments found.|false
greateZero|int|No comments found.|false
newConfigId|int|No comments found.|false
loginName|string|No comments found.|false
notNullphoneNum|int|No comments found.|false
creditState|int|No comments found.|false


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据
└─totalNum|int|No comments found.
└─currPage|int|No comments found.
└─pageSize|int|No comments found.
└─data|array|接口响应数据
└─totalPages|int|No comments found.


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":593,
	"DEF_ERRMSG_SUCCESS":"7p7jyt",
	"errCode":601,
	"errMsg":"77wjnb",
	"data":{
		
	}
}
```

## 订单详情
**URL:** http://localhost:8080/applet/detail

**Type:** get

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|No comments found.|true


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":726,
	"DEF_ERRMSG_SUCCESS":"sfei9e",
	"errCode":885,
	"errMsg":"2luf5s",
	"data":{
		
	}
}
```

## 订单流程信息
**URL:** http://localhost:8080/applet/rentState

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|No comments found.|true


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":728,
	"DEF_ERRMSG_SUCCESS":"kwxlv6",
	"errCode":542,
	"errMsg":"3zr174",
	"data":{
		
	}
}
```

## 订单物流信息
**URL:** http://localhost:8080/applet/logistics

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|No comments found.|true


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":459,
	"DEF_ERRMSG_SUCCESS":"a7hhcg",
	"errCode":912,
	"errMsg":"e9pv9n",
	"data":{
		
	}
}
```

## 取消订单
**URL:** http://localhost:8080/applet/cancelOrder

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|No comments found.|false
state|int|No comments found.|false
createBy|number|No comments found.|false
createMan|string|No comments found.|false
remark|string|No comments found.|false
returnLogisticsNo|string|No comments found.|false
imei|string|No comments found.|false
snCode|string|No comments found.|false
businessNo|string|No comments found.|false
discountFee|number|No comments found.|false
callType|int|No comments found.|false
isSms|boolean|No comments found.|false


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":432,
	"DEF_ERRMSG_SUCCESS":"egpawm",
	"errCode":722,
	"errMsg":"ubyc37",
	"data":""odkbh1""
}
```

## 确认签收
**URL:** http://localhost:8080/applet/signedOrder

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|No comments found.|false
state|int|No comments found.|false
createBy|number|No comments found.|false
createMan|string|No comments found.|false
remark|string|No comments found.|false
returnLogisticsNo|string|No comments found.|false
imei|string|No comments found.|false
snCode|string|No comments found.|false
businessNo|string|No comments found.|false
discountFee|number|No comments found.|false
callType|int|No comments found.|false
isSms|boolean|No comments found.|false


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":962,
	"DEF_ERRMSG_SUCCESS":"r27ali",
	"errCode":401,
	"errMsg":"mlxlly",
	"data":""yo2an4""
}
```

## 手动扣款
**URL:** http://localhost:8080/applet/suerPay

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
rentRecordNo|string|No comments found.|false
state|int|No comments found.|false
createBy|number|No comments found.|false
createMan|string|No comments found.|false
remark|string|No comments found.|false
returnLogisticsNo|string|No comments found.|false
imei|string|No comments found.|false
snCode|string|No comments found.|false
businessNo|string|No comments found.|false
discountFee|number|No comments found.|false
callType|int|No comments found.|false
isSms|boolean|No comments found.|false


**Request-example:**
```
smart-doc currently cannot provide examples of parameters for the RequestParam request mode.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":41,
	"DEF_ERRMSG_SUCCESS":"1o03f1",
	"errCode":212,
	"errMsg":"e040v2",
	"data":""j5iqo1""
}
```

## 分单
**URL:** http://localhost:8080/applet/assginLoginName

**Type:** post

**Content-Type:** application/x-www-form-urlencoded

**Request-headers:**

Name | Type|Description
---|---|---
access_token|string|Basic auth credentials
user_uuid|string|User Uuid key



**Request-example:**
```
No request parameters are required.
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|No comments found.
DEF_ERRMSG_SUCCESS|string|No comments found.
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":548,
	"DEF_ERRMSG_SUCCESS":"4fvyl1",
	"errCode":747,
	"errMsg":"kalxkr",
	"data":{
		
	}
}
```

# Error code list
Error code |Description
---|---
0000|success
1001|必选参数为空
1002|参数格式错误
9999|系统繁忙，请稍后再试....
