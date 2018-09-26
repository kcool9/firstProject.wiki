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

# 信省通道确认提交订单第二步 app2.2
**URL:** http://192.168.2.105:7009/api/order/submitOrderTwo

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
marital|int|婚姻状况 0未婚、1已婚、2离婚 3其他|true
childrens|int|子女个数 0 ：0个 1：1个 2：2个 3：3个 4：>3个|true
monthlyIncome|int|月收入 1：<=1000 2：1000-2000 3：2000-3000 4：3000-4000 5：4000-6000 6：6000-8000
7：8000-10000 8：10000-15000 9：>15000|true
monthlyExpend|int|月支出 1：<=1000 2：1000-2000 3：2000-3000 4：3000-4000 5：4000-6000 6：6000-8000
7：8000-10000 8：10000-15000 9：>15000|true
creditCardNum|int|信用卡数量 0:0张 1：1张 2:2张 3:3张 4:4张 5：>5张|true
qqNum|string|QQ号|true
liveProv|string|现居住地 省份|true
liveCity|string|现居住地 城市|true
liveArea|string|现居住地 区域|false
liveAddress|string|现居住地 地址|true
residentialType|int|住宅类型 1自有 2租住 3公司宿舍 4学校宿舍|true
liveTime|string|现居住地居住时间 YYYY-MM|true
companyType|int|现单位性质：1国有 2个体 3私企 4集体 5外商 6农民 7其他|true
companyName|string|单位/学校 名称|true
entryTime|string|入职时间(YYYY-MM-DD)|true
workingLife|int|工作年限 0：0年 1：1年 2:2年 3：3-5年 4：5-8年 5：8-10年 6：>10年|true
workNo|string|工号/学号|true
companyProv|string|公司 省|true
companyCity|string|公司 市|true
companyArea|string|公司 区|false
companyAddress|string|公司 详细地址|true
studentCard|string|学生证url|false
companyContactNumber|string|单位联系电话|true
contactName|string|联系人|true
contactPhone|string|联系人电话|true
contactRelation|int|联系人关系 1父母 2配偶|true
lng|string|经度|true
lat|string|纬度|true
phoneModel|string|手机型号|false
imei|string|设备imei号|false
emergencyContact|string|紧急联系人|true
emergencyContactPhone|string|紧急联系人电话|true
relationship|int|紧急联系人关系 （1父母 2朋友 3同事 4同学 5配偶 6兄弟 7 姐妹 8 其他）|true
education|int|学历 初中及以下-1 高中/中专-2 大专-3 本科-4 硕士-5 博士及以上-6|true


**Request-example:**
```
{
	"rentRecordNo":"hf0xrp",
	"marital":584,
	"childrens":17,
	"monthlyIncome":21,
	"monthlyExpend":662,
	"creditCardNum":662,
	"qqNum":"n60wa4",
	"liveProv":"wn0how",
	"liveCity":"kiwyon",
	"liveArea":"089bow",
	"liveAddress":"Suite 270 崔路79226号， 衡码市， 渝 167896",
	"residentialType":828,
	"liveTime":"2018-09-26 14:41:19",
	"companyType":885,
	"companyName":"泽洋.雷",
	"entryTime":"2018-09-26",
	"workingLife":223,
	"workNo":"ws7z6p",
	"companyProv":"aaze5c",
	"companyCity":"3vzpzb",
	"companyArea":"g2b8o4",
	"companyAddress":"Suite 270 崔路79226号， 衡码市， 渝 167896",
	"studentCard":"ng0s5z",
	"companyContactNumber":"0w2ts9",
	"contactName":"泽洋.雷",
	"contactPhone":"15245777277",
	"contactRelation":621,
	"lng":"y6ix7e",
	"lat":"wm6s62",
	"phoneModel":"hkqgih",
	"imei":"dgti1i",
	"emergencyContact":"7uxu0r",
	"emergencyContactPhone":"15245777277",
	"relationship":187,
	"education":929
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
	"DEF_ERRCODE_SUCCESS":728,
	"DEF_ERRMSG_SUCCESS":"gqtt2b",
	"errCode":00000,
	"errMsg":"acb7ue",
	"data":"bzgqat"
}
```

