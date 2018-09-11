

# Fastjson和Jackson注解支持测试
## Jackson注解支持测试
**URL:** null/json/jacksonTest

**Type:** get

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
username|string|用户名|false
idCard|string|身份证号|false


**Request-example:**
```
{
	"username":"鸿煊.魏",
	"idCard":"ch21n0"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
name|string|用户名


**Response-example:**
```
{
	"name":"鸿煊.魏"
}
```

## fastjson注解支持测试
**URL:** null/json/fastjsonTest

**Type:** get

**Content-Type:** application/json; charset=utf-8


**Request-parameters:**

Parameter | Type|Description|Required
---|---|---|---
username|string|用户名|false
idCard|string|身份证号|false


**Request-example:**
```
{
	"username":"鸿煊.魏",
	"idCard":"pyoqdr"
}
```
**Response-fields:**

Field | Type|Description
---|---|---
name|string|用户名


**Response-example:**
```
{
	"name":"鸿煊.魏"
}
```

