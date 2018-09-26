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
userHistory|object|用户对象（用于风控）|false
└─id|number|id|false
└─userId|number|用户ID|false
└─rentRecordNo|string|租机编号|false
└─phoneNum|string|手机号|false
└─loginPassword|string|登录密码|false
└─gender|int|性别 0-未知 1-男2-女|false
└─channelType|string|用户来源|false
└─deviceId|string|设备imei号|false
└─deviceType|string|设备机型|false
└─osType|string|操作系统类型|false
└─appVersion|string|应用版本号|false
└─sourceType|string|用户来源|false
└─avatar|string|头像地址|false
└─nickName|string|昵称|false
└─realName|string|真实姓名|false
└─idNo|string|身份证|false
└─zhimaScore|int|用户最新芝麻分|false
└─cardFaceUrl|string|身份证正面URL|false
└─cardBackUrl|string|身份证反面URL|false
└─faceAuthUrl|string|人脸识别认证照片url地址|false
└─realnameCertState|int|实名认证状态 0-未认证 1-已认证|false
└─residenceAddress|string|户籍地址-ocr|false
└─issuingAuthority|string|签发机关-OCR|false
└─effectiveStartDate|string|开始有效日期-OCR|false
└─effectiveEndDate|string|结束有效日期-OCR|false
└─authAlipayUserId|string|支付宝user_id|false
└─authWeixinOpenId|string|微信open_id|false
└─userStatus|int|用户状态  1-正常 2-禁用|false
└─birthday|string|birthday|false
└─age|int|年龄|false
└─job|int|职业 1.学生、2工程师、3行政人员、4自由职业、5公务员、6销售、7个体户、8教师、9医生、10护士、11导游、12教练、13翻译、14产品经理、15会计师、16商务、17快递、18企业高管、19项目经理|false
└─education|int|初中及以下-1 高中/中专-2 大专-3 本科-4  硕士-5  博士及以上-6|false
└─industry|int|行业：1 政府机关、2 医院、3 教育、4 培训、5 IT相关、6 金融、7 保险、8 家政、9 餐饮、10 旅游、11 商业、12 农业、13 其他；|false
└─monthIncome|string|月收入|false
└─phoneUserTime|string|手机使用时长|false
└─userEmail|string|用户邮箱|false
└─companyName|string|单位名称|false
└─entryTime|string|入职时间|false
└─position|string|职务|false
└─companyContactNumber|string|公司联系电话|false
└─companyAddress|string|公司地址|false
└─schoolName|string|学校名称|false
└─livingExpenses|string|生活费|false
└─schoolAddress|string|学校地址|false
└─hasLoanRecord|int|有无贷款 0-无  1-有|false
└─loanAmount|string|贷款金额|false
└─monthRepayment|string|月还款|false
└─marital|int|婚姻状况 0未婚、1已婚、2离婚；|false
└─createTime|string|createTime|false
└─updateTime|string|updateTime|false
└─watchListValue|int|行业关注名单对应的值	0-不存在逾期,1-逾期轻微,2-逾期中等,3-逾期严重,9-待查询|false
└─zhimaScoreRefreshTime|string|芝麻分最后一次刷新时间|false
└─otherInfo|string|其他信息|false
└─childrens|int|子女个数 0 ：0个 1：1个 2：2个 3：3个 4：>3个|false
└─monthlyIncome|int|月收入 1：<=1000 2：1000-2000 3：2000-3000 4：3000-4000 5：4000-6000 6：6000-8000
7：8000-10000 8：10000-15000 9：>15000|false
└─monthlyExpend|int|月支出 1：<=1000 2：1000-2000 3：2000-3000 4：3000-4000 5：4000-6000 6：6000-8000
7：8000-10000 8：10000-15000 9：>15000|false
└─creditCardNum|int|信用卡数量 0:0张 1：1张 2:2张 3:3张 4:4张 5：>5张|false
└─qqNum|string|QQ号|false
└─liveProv|string|现居住地 省份|false
└─liveCity|string|现居住地 城市|false
└─liveArea|string|现居住地 区域|false
└─liveAddress|string|现居住地 地址|false
└─residentialType|int|住宅类型 1自有 2租住 3公司宿舍 4学校宿舍|false
└─liveTime|string|现居住地居住时间 YYYY-MM|false
└─companyType|int|现单位性质：1国有 2个体 3私企 4集体 5外商 6农民 7其他|false
└─workingLife|int|工作年限 0：0年 1：1年 2:2年 3：3-5年 4：5-8年 5：8-10年 6：>10年|false
└─workNo|string|工号/学号|false
└─companyProv|string|公司 省|false
└─companyCity|string|公司 市|false
└─companyArea|string|公司 区|false
└─studentCard|string|学生证url|false
└─contactName|string|联系人|false
└─contactPhone|string|联系人电话|false
└─contactRelation|int|联系人关系 1父母 2配偶|false
└─jdScore|string|小白信用分|false
└─inviteCode|string|邀请码|false
└─ocrVideoUrl|string|视频认证地址|false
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
	"userHistory":{
		"id":654,
		"userId":143,
		"rentRecordNo":"8ivqcy",
		"phoneNum":"7hrsn0",
		"loginPassword":"p07dls",
		"gender":375,
		"channelType":"bavz61",
		"deviceId":"mlveps",
		"deviceType":"5iu9gp",
		"osType":"8w1lp5",
		"appVersion":"dd4ses",
		"sourceType":"rh06uv",
		"avatar":"l6mumu",
		"nickName":"joel.jacobi",
		"realName":"泽洋.雷",
		"idNo":"xkz49d",
		"zhimaScore":932,
		"cardFaceUrl":"www.xn---xn--kd3a-f07ro011b.io",
		"cardBackUrl":"www.xn---xn--kd3a-f07ro011b.io",
		"faceAuthUrl":"www.xn---xn--kd3a-f07ro011b.io",
		"realnameCertState":760,
		"residenceAddress":"Suite 270 崔路79226号， 衡码市， 渝 167896",
		"issuingAuthority":"4rrckp",
		"effectiveStartDate":"2018-09-26",
		"effectiveEndDate":"2018-09-26",
		"authAlipayUserId":"7b5ojd",
		"authWeixinOpenId":"s5491y",
		"userStatus":143,
		"birthday":"2018-09-26",
		"age":32,
		"job":907,
		"education":855,
		"industry":713,
		"monthIncome":"lu6hwt",
		"phoneUserTime":"2018-09-26 14:41:19",
		"userEmail":"熠彤.邓@gmail.com",
		"companyName":"泽洋.雷",
		"entryTime":"2018-09-26",
		"position":"xd4zb0",
		"companyContactNumber":"98w7eh",
		"companyAddress":"Suite 270 崔路79226号， 衡码市， 渝 167896",
		"schoolName":"泽洋.雷",
		"livingExpenses":"cfokjr",
		"schoolAddress":"Suite 270 崔路79226号， 衡码市， 渝 167896",
		"hasLoanRecord":96,
		"loanAmount":"hdh2vr",
		"monthRepayment":"kidpau",
		"marital":993,
		"createTime":"2018-09-26",
		"updateTime":"2018-09-26",
		"watchListValue":351,
		"zhimaScoreRefreshTime":"2018-09-26",
		"otherInfo":"jzwp6m",
		"childrens":203,
		"monthlyIncome":639,
		"monthlyExpend":242,
		"creditCardNum":917,
		"qqNum":"ecksph",
		"liveProv":"citp7w",
		"liveCity":"boswzu",
		"liveArea":"4ektha",
		"liveAddress":"Suite 270 崔路79226号， 衡码市， 渝 167896",
		"residentialType":636,
		"liveTime":"2018-09-26 14:41:19",
		"companyType":287,
		"workingLife":147,
		"workNo":"mvveyn",
		"companyProv":"3zlv5p",
		"companyCity":"1qi923",
		"companyArea":"1d0ppy",
		"studentCard":"c0yseo",
		"contactName":"泽洋.雷",
		"contactPhone":"15245777277",
		"contactRelation":358,
		"jdScore":"u8dny2",
		"inviteCode":"64244",
		"ocrVideoUrl":"www.xn---xn--kd3a-f07ro011b.io"
	},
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

