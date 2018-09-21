# 下单地址管理

Author	Version		Date		Changes
临时工 	1.0  		2018年9月21日 	Created
## 添加或者修改地址信息
**URL:** http://192.168.2.105:7009/api/orderAddress/addOrUpdate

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
id|number|ID|false
userId|number|用户ID|true
prov|string|省份|true
city|string|城市|true
area|string|地区|true
address|string|详细地址|true
phoneNum|string|手机号码|true
realName|string|收件人|true
createTime|string|createTime|false
updateTime|string|updateTime|false


**Request-example:**
```
{
	"id":91,
	"userId":410,
	"prov":"gw4n8x",
	"city":"yw2u2p",
	"area":"mpu25s",
	"address":"Suite 173 廖中心96号， 西阳市， 鄂 090338",
	"phoneNum":"5ecurc",
	"realName":"风华.宋",
	"createTime":"2018-09-21",
	"updateTime":"2018-09-21"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
DEF_ERRCODE_SUCCESS|int|默认操作成功时的错误码(0)
DEF_ERRMSG_SUCCESS|string|默认操作成功时的返回消息
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":642,
	"DEF_ERRMSG_SUCCESS":"tmtwou",
	"errCode":260,
	"errMsg":"mld6v8",
	"data":{
		
	}
}
```

## 查询用户下单地址信息
**URL:** http://192.168.2.105:7009/api/orderAddress/queryInfo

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
DEF_ERRCODE_SUCCESS|int|默认操作成功时的错误码(0)
DEF_ERRMSG_SUCCESS|string|默认操作成功时的返回消息
errCode|int|No comments found.
errMsg|string|No comments found.
data|object|接口响应数据
└─id|number|ID
└─userId|number|用户ID
└─prov|string|省份
└─city|string|城市
└─area|string|地区
└─address|string|详细地址
└─phoneNum|string|手机号码
└─realName|string|收件人
└─createTime|string|createTime
└─updateTime|string|updateTime


**Response-example:**
```
{
	"DEF_ERRCODE_SUCCESS":704,
	"DEF_ERRMSG_SUCCESS":"68kxu5",
	"errCode":306,
	"errMsg":"gz2z4w",
	"data":{
		"id":147,
		"userId":491,
		"prov":"mp8hti",
		"city":"s7yejj",
		"area":"s3u9er",
		"address":"Suite 173 廖中心96号， 西阳市， 鄂 090338",
		"phoneNum":"f8qebx",
		"realName":"风华.宋",
		"createTime":"2018-09-21",
		"updateTime":"2018-09-21"
	}
}
```

