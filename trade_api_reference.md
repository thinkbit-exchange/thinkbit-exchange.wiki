# 交易 API 参考

## 概述
## 概述
### 1. 协议及请求
仅支持**HTTPS**协议，**POST**请求，上行和下行消息体均为JSON格式

### 2. 请求时间校验
1. 请求JSON数据中必须存在**nonce**字段，其值为**Unix time**，单位为毫秒；
2. **nonce**容许范围为当前时间**正负十五秒**，请求的最小时间间隔为**100毫秒**；
3. **nonce**重复的请求将被拒绝；
4. **nonce**需要逐次递增，否则请求将被拒绝。

### 3. 请求频率限制
1. API默认最小请求间隔时间为**100毫秒**，如果需要更高的请求频率可通过申请获得；
2. 每分钟请求数量为**60次**。

### 4. 请求签名校验
请求头中必须带**key**和**signature**两个参数用于签名验证

#### 签名步骤
1. 将请求的JSON数据转为字符串；
2. 使用申请的到的API **secret**作为HMAC key对JSON字符串进行SHA512签名，得到的HEX格式字符串作为**signature**；
3. 将申请到的API **key**和**signature**添加到请求头中。

#### 签名示例
假定API key为abcdef，API secret为123456  
1\. 请求消息体为:
``` javascript
{
    "pair": "ETH_BTC",
    "price": 0.1,
    "amount": 1.0,
    "nonce": 1519808456000
}
```

Python 签名代码片段  
body为JSON文本，如下：
``` python
import hmac
from hashlib import sha512

class ThinkBitApiClient(object):
    def __init__(self, api_key=None, api_secret=None):
        self.api_key = api_key
        self.api_secret = api_secret

    # 签名函数
    def sign(self, data):
        sign = hmac.new(self.api_secret, data, sha512) 
        return sign.hexdigest()
```
Java 签名代码片段  
body为JSON文本，如下：  
``` java
import org.apache.commons.codec.digest.HmacAlgorithms;
import org.apache.commons.codec.digest.HmacUtils;

public class ThinkBitApiClient {

    private final String apiKey;
    private final String apiSecret;

    public ThinkBitApiClient(String apiKey, String apiSecret) {
        this.apiKey = apiKey;
        this.apiSecret = apiSecret;
    }

    // 签名函数
    public String sign(String body) {
        HmacUtils hmac = new HmacUtils(HmacAlgorithms.HMAC_SHA_512, this.apiSecret);
        return hmac.hmacHex(body);
    }
}
```

2\. 用123456对消息体做HMACSHA512得到HEX格式签名:
``` text
b70ef30c20c423dd5c63e210b17244a7dce750b7657f85fb67271cc60d5f875621434fa918caddca6469f3b460ba4e0980bd971d03ef62187028da5278a419bf
```

3\. 将abcdef和得到的签名字符串添加到请求头:
``` text
api_key: abcdef
signature: b70ef30c20c423dd5c63e210b17244a7dce750b7657f85fb67271cc60d5f875621434fa918caddca6469f3b460ba4e0980bd971d03ef62187028da5278a419bf
```

### 5. 错误通知
如果存在错误，则下行消息体中存在**error**字段，其值为错误说明。

## 账户服务

### 1. 查询余额

URI:
**/v1/account/balance**  
请求消息体：

| 参数名         | 说明          | 类型  | 是否必需 |
| ------------- |:------------- | :----:| :-----:|
| currency | 币种，不填则查询所有余额不为零的币种 | 字符串 | 否 |

响应消息体：

| 参数名 | 说明 | 类型  |
| --- |:------ | :----:|
| key | 币种 | 字符串 |
| value | 余额 | 数字 |

示例  
传递**currency**参数情况下，请求消息体：
``` javascript
{
  "currency": "BTC",
  "nonce": 1519808123123
}
```
响应消息体：
``` javascript
{
  "BTC": 123.12345678
}
```

不传递**currency**参数情况下，请求消息体：
``` javascript
{
  "nonce": 1519808123124
}
```
响应消息体：
``` javascript
{
  "BTC": 123.12345678,
  "ETH": 234.23456789
}
```

## 订单服务

### 1. 创建订单
URI:**/v1/order/create**  
请求消息体：

| 参数名         | 说明          | 类型  | 是否必需 |
| ------------- |:------------- | :----:| :-----:|
| pair | 交易对名称 | 字符串 | 是 |
| type | 订单类型，market为市价单，limit为限价单 | 字符串 | 是 |
| side | 订单方向，buy、BUY为买单，sell、SELL为卖单 | 字符串 | 是 |
| price | 报价 | 浮点型，当type为market时可以不传递本参数 | 由type决定 |
| amount | 报量 | 浮点型 | 是 |
| make_only | 是否为MakeOnly单 | 布尔值 true、false | 否 |

响应消息体： 

| 参数名         | 说明          | 类型  |
| ------------- |:------------- | :----:|
| order_id | 订单号 | 字符串 |

示例：  
创建市价单，请求消息体：
``` javascript
{
    "pair": "ETH_BTC",
    "type": "market",
    "side": "buy",
    "amount": 10,
    "nonce": 1519808124125
}
```

创建限价单，请求消息体：
``` javascript
{
    "pair": "ETH_BTC",
    "type": "limit",
    "side": "buy",
    "price": 0.15,        // 限价单必须存在price参数
    "amount": 10,
    "nonce": 1519808124125
}
```

响应消息体：
``` javascript
{
    "order_id": "123456"
}
```

### 2 查询订单
URI:**/v1/order/query**

请求消息体：

| 参数名         | 说明          | 类型  | 是否必需 |
| ------------- |:------------- | :----:| :-----:|
| order_id | 订单号 | 字符串 | 是 |

响应消息体：  

订单格式：

| 参数名         | 说明          | 类型  |
| ------------- |:------------- | :----:|
| order_id | 订单号 | 字符串 |
| pair | 交易对名称 | 字符串 |
| type | 类型，market或limit | 字符串 |
| side | 操作方向，buy或sell | 字符串 |
| price | 报价，市价单为0 | 浮点型 |
| amount | 下单量 | 浮点型 |
| unclosed | 未成交量 | 浮点型 |
| create_time | 下单时间，毫秒数 | 整型 |
| remove_time | 撤单时间，毫秒数 | 整型 |
| transactions | 成交记录 | 数组 |

成交单格式：

| 参数名         | 说明          | 类型  |
| ------------- |:------------- | :----:|
| price | 成交价 | 浮点型 |
| amount | 成交量 | 浮点型 |
| create_time | 成交时间，毫秒数 | 整型 |

示例  
请求消息体：
``` javascript
{
    "order_id": "12345678",
    "nonce": 1519808125126
}
```
响应消息体：
``` javascript
{
    "order_id": "12345678",
    "pair": "ETH_BTC",
    "type": "limit",
    "side": "buy",
    "price": 0.123456,
    "amount": 123.45,
    "unclosed": 23.45,
    "create_time": 1520312755000,
    "remove_time": 1520312756000,
    "transactions":
    [
        {
            "price": 0.123455,
            "amount": 123.45,
            "create_time": 1520312755000
        }
    ]
}
```

### 3 撤销订单（仅对限价单有效）
URI:**/v1/order/cancel**

请求消息体：

| 参数名         | 说明          | 类型  | 是否必需 |
| ------------- |:------------- | :----:| :-----:|
| order_id | 订单号 | 字符串 | 是 |

响应消息体：  
空json对象

示例  
请求消息体：
``` javascript
{
    "order_id": "12345678",
    "nonce": 1519808126126
}
```
响应消息体：
``` javascript
{}
```