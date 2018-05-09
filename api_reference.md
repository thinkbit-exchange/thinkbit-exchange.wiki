# ThinkBit Pro API 参考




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

### 2 查询订单（仅对限价单有效）
URI:**/v1/order/query**

请求消息体：

| 参数名         | 说明          | 类型  | 是否必需 |
| ------------- |:------------- | :----:| :-----:|
| order_id | 订单号，不填则返回所有未成交订单 | 字符串 | 否 |

响应消息体：  
数组，成员结构为：

| 参数名         | 说明          | 类型  |
| ------------- |:------------- | :----:|
| order_id | 订单号 | 字符串 |
| pair | 交易对名称 | 字符串 |
| side | 操作方向，buy或sell | 字符串 |
| price | 报价 | 浮点型 |
| amount | 下单量 | 浮点型 |
| unclosed | 未成交量 | 浮点型 |
| create_time | 下单时间，毫秒数 | 整型 |

示例  
传递**order_id**参数情况下，请求消息体：
``` javascript
{
    "order_id": "12345678",
    "nonce": 1519808125126
}
```
响应消息体：
``` javascript
[
    {
        "order_id": "12345678",
        "pair": "ETH_BTC",
        "side": "buy",
        "price": 0.123456,
        "amount": 123.45,
        "unclosed": 23.45,
        "create_time": 1520312755000
    }
]
```
不传递**order_id**参数情况下，请求消息体：
``` javascript
{
    "nonce": 1519808125126
}
```
响应消息体：
``` javascript
[
    {
        "order_id": "12345678",
        "pair": "ETH_BTC",
        "side": "buy",
        "price": 0.123456,
        "amount": 123.45,
        "unclosed": 23.45,
        "create_time": 1520312755000
    },
    {
        "order_id": "12345679",
        "pair": "ETH_BTC",
        "side": "sell",
        "price": 0.123457,
        "amount": 123.45,
        "unclosed": 23.45,
        "create_time": 1520312755000
    }
]
```

### 3 查询已成交的市价订单
URI:**/v1/order/query/closed**

请求消息体：

| 参数名         | 说明          | 类型  | 是否必需 |
| ------------- |:------------- | :----:| :-----:|
| order_id | 订单号，不填则返回所有已经成交订单 | 字符串 | 否 |

响应消息体：  
数组，成员结构为：

| 参数名         | 说明          | 类型  |
| ------------- |:------------- | :----:|
| order_id | 订单号 | 字符串 |
| pair | 交易对名称 | 字符串 |
| side | 操作方向 | 字符串 |
| price | 报价，市价单报价恒为0 | 浮点型 |
| amount | 下单量 | 浮点型 |
| unclosed | 未成交量，市价单为成交量恒为0 | 浮点型 |
| create_time | 下单时间，毫秒数 | 整型 |

示例  
传递**order_id**参数情况下，请求消息体：
``` javascript
{
    "order_id": "12345678",
    "nonce": 1519808125126
}
```
响应消息体：
``` javascript
[
    {
        "order_id": "12345678",
        "pair": "ETH_BTC",
        "side": "buy",
        "price": 0.0,
        "amount": 123.45,
        "unclosed": 0.0,
        "create_time": 1520312755000
    }
]
```
不传递**order_id**参数情况下，请求消息体：
``` javascript
{
    "nonce": 1519808125126
}
```
响应消息体：
``` javascript
[
    {
        "order_id": "12345678",
        "pair": "ETH_BTC",
        "side": "buy",
        "price": 0.0,
        "amount": 123.45,
        "unclosed": 0.0,
        "create_time": 1520312755000
    },
    {
        "order_id": "12345679",
        "pair": "ETH_BTC",
        "side": "sell",
        "price": 0.0,
        "amount": 123.45,
        "unclosed": 0.0,
        "create_time": 1520312755000
    }
]
```

### 4 撤销订单（仅对限价单有效）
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
    "pair": "ETH_BTC",
    "order_id": "12345678",
    "nonce": 1519808126126
}
```
响应消息体：
``` javascript
{}
```



# 行情数据 API 参考


## 数据格式

### JSON简介

关于JSON，摘录自[维基百科](https://zh.wikipedia.org/wiki/JSON)，如下：
> **JSON**（JavaScript Object Notation）是一种由道格拉斯·克罗克福特构想和设计、轻量级的数据交换语言，该语言以易于让人阅读的文字为基础，用来传输由属性值或者序列性的值组成的数据对象。尽管JSON是Javascript的一个子集，但JSON是独立于语言的文本格式，并且采用了类似于C语言家族的一些习惯。<br/>
  JSON 数据格式与语言无关，脱胎于 JavaScript，但目前很多编程语言都支持 JSON 格式数据的生成和解析。JSON 的官方 MIME 类型是 application/json，文件扩展名是 .json。


- 所有API上行、下行数据皆为JSON格式，
- 下行数据中固定包含code、data字段；
- code字段为状态码，0为正常，其他状态码请参阅[状态码][$StatusCode]章节；data字段为数据。

示例如下：
``` javascript
{
    "code": 0,
    "data": ...
}
```



### 状态码

#### 1001 参数缺失

示例如下：

``` javascript
{
    "code": 1001,     // 状态码
    "data": "pair"    // 缺失的参数
}
```

#### 1002 参数无效

示例如下：

``` javascript
{
    "code": 1002,     // 状态码
    "data": "pair"    // 无效的参数
}
```



#### 1003 参数类型不匹配

示例如下：

``` javascript
{
    "code": 1003,     // 状态码
    "data": "pair"    // 类型不匹配的参数
}
```

​

#### 1004 交易对不存在

示例如下：

``` javascript
{
    "code":1004,      // 状态码
    "data":"1111"     // 不存在的交易对名称
}
```



### 数据单元

#### 历史数据单元
用于各行情查询接口，本文中简称：**$History**

``` javascript
{
    "time":1521129600000,       // 时间，unixtime，单位毫秒
    "values":[
        150.602962,             // 开盘价
        150.961476,             // 收盘价，亦为最新成交价价
        150.000080,             // 最低价
        150.999616,             // 最高价
        111330.557216,          // 成交量
        16755126.029884456892,	// 成交额
        150.195434,             // 上一周期收盘价，可以理解为昨日收盘价
        2214,                   // 成交笔数
        59.656127618343         // 现量，最新成交价价对应的成交量
    ],
    "pair":"ETH_BTC"            // 交易对名称
}
```



#### 成交数据单元

用于逐笔成交查询、推送接口，本文中简称：**$Deal**
``` Javascript
{
    "time":1521130484607,   // 时间，unixtime，单位毫秒
    "values":[
        150.961476,         // 成交价格
        20.586709           // 成交数量
    ],
    "side": "buy"           // 方向，buy为买入，sell为卖出
}
```



#### 订单数据单元

用于订单推送接口，本文中简称：**$Order**
``` javascript
{
    "time": 1520849184582,  // 时间，unixtime，单位为毫秒
    "values": [
        150.961256,         // 价格
        183.187536          // 数量
    ],
    "side": "buy"           // 方向，buy为买入，sell为卖出
}
```



#### 简化订单数据单元

用于多空双方查询接口，本文中简称：**$OrderLite**
``` javascript
{
    "values": [
        150.961256, //价格
        183.187536  //数量
    ]
}
```



### 关键字

#### 周期参数
用于各行情查询、推送接口，本文中简称：**$Period**

|  参数  | 定义  |
| :---: | :---: |
|  1m   |  一分钟  |
|  5m   |  五分钟  |
|  15m  | 十五分钟 |
|  30m  | 三十分钟 |
|  1h   |  一小时  |
|  2h   |  两小时  |
|  4h   |  四小时  |
|  6h   |  六小时  |
|  12h  | 十二小时 |
|  1d   |    日    |
|  1w   |    周    |
|  1M   |    月    |



#### 统计参数

##### 浮点数末位保留精度
用于多空双方查询、订单推送接口，进位模式half_even，本文中简称：**$Accuracy**

| 参数 |     定义      |
| :--: | :-----------: |
|  1   |  精度保留为1  |
|  2   | 精度保留为2.5 |
|  5   |  保留精度为5  |



##### 浮点位偏移量

用于涉及买卖双方的API，进位模式half_even，可选范围：**0～10**；
偏移量最大为10，当交易品种浮点位精度小于10时，最大偏移量为该交易品种浮点位精度，本文中简称：**$Offset**



## REST API 参考

### REST简介

关于REST风格，摘录自[维基百科](https://zh.wikipedia.org/wiki/具象状态传输)，如下：
> **可重新表达的状态迁移**（REST，英文：Representational State Transfer）是Roy Thomas Fielding博士于2000年在他的博士论文中提出来的一种万维网软件架构风格，目的是便于不同软件/程序在网络（例如互联网）中互相传递信息。<br/>
  目前在三种主流的Web服务实现方案中，因为REST模式与复杂的SOAP和XML-RPC相比更加简洁，越来越多的web服务开始采用REST风格设计和实现。例如，Amazon.com提供接近REST风格的Web服务运行图书查询；雅虎提供的Web服务也是REST风格的。

### 报价数据

查询指定交易对行情报价  
URI：**/v1/ticker**  
请求方式：**GET**  
请求参数：

| 参数名 | 类型   | 说明       | 是否必需 |
| :----- | :----- | :--------- | :------: |
| pair   | 字符串 | 交易对名称 |    否    |

响应格式：
``` javascript
{
    "code":0,
    "data": {
        "quote_change_24h": "-0.00079634%",   // 24小时涨跌幅
        "current": "150.57",                  // 最新成交价
        "best_sell": "150",                   // 最佳卖出价，即：卖一价
        "volume_current": "70.15",            // 现量，即：最新成交价对应的成交量
        "volume_24h": "560832.04",            // 24小时累积成交量
        "time": 1524466326697,                // 当前时间，单位为毫秒
        "best_buy": "151"                     // 最佳买入价，即：买一价
    }
}
```



### 大盘数据

查询指定或全部交易品种行情快照  
URI：**/v1/market**  
请求方式：**GET**  
请求参数：

| 参数名         | 类型        | 说明  | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| pairs | 字符串 | 交易对名称；<br/>可以使用逗号分隔传递多个pair；<br/>不传递该参数为全部交易品种。 | 否 |

响应格式：  
历史对象集合，请参阅：[$History][$History]，示例如下：
``` javascript
{
    "code": 0,
    "data":[
        $History,	// 历史数据单元
        ...
        $History
    ]
}
```



### 单个交易交易对历史行情数据

指定结果集长度查询单个品种历史行情  
URI：**/v1/history**  
请求方式：**GET**  
请求参数：

| 参数名 | 类型     | 说明                         | 是否必需 |
| :----- | :------- | :--------------------------- | :------: |
| pair   | 字符串   | 交易对名称                   |    是    |
| period | 字符串 | 行情周期，请参阅：[$Period][$Period] |    是    |
| size | 整型 | 结果集长度 | 是 |

响应格式：  
历史数据集合，单个元素格式请参阅：[$History][$History]，示例如下：

``` javascript
{
    "code": 0,
    "data":[
        $History,	// 历史数据单元
        ...
        $History
    ]
}
```



### 单个交易对某历史时期行情数据

指定时间段查询单个交易品种历史行情  
URI：**/v1/history_by_unixtime**  
请求方式：**GET**  
请求参数：

| 参数名         | 类型        | 类型  | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| period | 字符串 | 行情周期，请参阅：[$period][$period] | 是 |
| begin | 长整型 | 查询起始时间，Unix time，以毫秒为单位 | 是 |
| end | 长整型 | 查询结束时间，Unix time，以毫秒为单位 | 是 |

响应格式：  
历史对象集合，单个元素格式请参阅：[$History][$History]，示例如下：

``` javascript
{
    "code": 0,
    "data":[
        $History,	// 历史数据单元
        ...
        $History
    ]
}
```



### 逐笔成交数据

查询单个品种逐笔成交数据  
URI：**/v1/deal/list**  
请求方式：**GET**  
请求参数：

| 参数名 | 类型   | 说明       | 是否必需 |
| ------ | ------ | ---------- | :------: |
| pair   | 字符串 | 交易对名称 |    是    |
| size   | 整型   | 结果集长度 |    是    |

响应格式：  
成交对象集合，单个元素格式请参阅：[$Deal][$Deal]，示例如下：

``` javascript
{
    "code": 0,
    "data":[
        $Deal,	// 成交数据单元
        ...
        $Deal
    ]
}
```



### 单个品种买卖双方数据

查询单个品种买入卖出数据  
URI：**/v1/handicap**  
请求方式：**GET**  
请求参数：

| 参数名         | 类型        | 说明 | 属否必需 |
| ------------- |:------------- | :-----| :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| size | 整型 | 结果集长度 | 是 |
| offset | 整型 | 浮点位偏移量，请参阅：[$Offset][$Offset] | 是 |
| accuracy | 整型 | 统计精度，请参阅：[$Accuracy][$Accuracy] | 是 |

响应格式：

| 参数名         | 类型    | 说明 |
| ------------- |:------------- | :-----|
| buy | 数组 | 买方订单档位集合，单个元素格式请参阅[$OrderLite][$OrderLite] |
| sell | 数组 | 买方订单档位集合，单个元素格式请参阅[$OrderLite][$OrderLite] |

示例：
``` javascript
{
    "code": 0,
    "data":{
        "buy":[           	// 买方
            $OrderLite,		// 简化订单数据单元
            ...
            $OrderLite
        ],
        "sell":[          	// 卖方
            $OrderLite,		// 简化订单数据单元
            ...
            $OrderLite
        ]
    }
}
```



## WebSocket API 参考

### WebSocket简介

关于WebSocket，摘录自[维基百科](https://zh.wikipedia.org/wiki/WebSocket)，如下：

> **WebSocket**是一种在单个TCP连接上进行全双工通讯的协议。WebSocket通信协议于2011年被IETF定为标准RFC 6455，并由RFC7936补充规范。WebSocket API也被W3C定为标准。<br/>
  WebSocket使得客户端和服务器之间的数据交换变得更加简单，允许服务端主动向客户端推送数据。在WebSocket API中，浏览器和服务器只需要完成一次握手，两者之间就直接可以创建持久性的连接，并进行双向数据传输。


### Topic

#### 连接

以Chrome为例，在console中操作大致如下：
``` javascript
var websocket = new WebSocketws(“wss://ws.thinkbit.com/v1/ticker”);
websocket.send(...)；// 上行json
```



#### 订阅

连接topic后发送订阅请求，以订阅大盘数据为例，如下：

``` javascript
{
    "action": "subscribe",
    "pairs": ["LTC_BTC", "ETH_BTC"]
}
```

订阅成功后，服务器会立即推送一次当前状态，后续当行情发生变化时再进行推送。


#### 退订

当需要退订推送时，以订阅参数向topic发送退订请求，以退订大盘数据为例，如下：

``` javascript
{
    "action": "unsubscribe",
    "pairs": ["LTC_BTC", "ETH_BTC"]
}
```

退订成功后，服务器会立即停止推送。


### 报价数据

Topic URI：**/v1/ticker**   
订阅格式

| 参数名 | 类型   | 说明       | 是否必需 |
| ------ | :----- | :--------- | :------: |
| pair   | 字符串 | 交易对名称 |    是    |

示例如下：

``` javascript
{
    "code":0,
    "data": {
        "current": "150.89850317",            // 现价
        "best_buy": "150.99950894",           // 买一价
        "best_sell": "150.0013599",           // 卖一价
        "volume_current": "36.71364382",      // 现量
        "volume_24h": "104144.1722226",       // 24小时成交量
        "best_buy_amount": "56.63998835",     // 买一量
        "best_sell_amount": "60.91023424",    // 卖一量
        "increment": "0",                     // 24小时价格变化量
        "time": 1525243947448,                // 时间，单位为毫秒
        "pair": "EOS_BTC"                     // 交易对名称
    }
}
```



### 大盘数据

Topic URI：**/v1/market**  
订阅格式：

| 参数名         | 类型        | 说明 | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| action | 字符串 | 订阅或者退订，<br/>不传递该参数默认为subscribe | 否 |
| pairs | 字符串 | 交易对名称，<br/>可以使用逗号分隔传递多个pair；<br/>不传递该参数为全部交易品种。 | 否 |

订阅指定交易对，示例如下：
``` javascript
{
    "action": "subscribe",
    "pairs": ["LTC_BTC", "ETH_BTC"]
}
```
订阅所有交易对，示例如下：

``` javascript
{
    "action": "subscribe"
}
```

推送格式：  
历史对象集合，请参阅：[$History][$History]，示例如下：

``` javascript
{
    "code": 0,
    "data":[
        $History,
        ...
        $History
    ]
}
```



### 单个交易对行情数据

Topic URI：**/v1/history**  
订阅格式：

| 参数名         | 类型        | 说明 | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| period | 字符串 | 行情周期，请参阅：[$period][$period] | 是 |

示例如下：
``` javascript
{
    "action": "subscribe",
    "pair": "ETH_BTC",      //交易交易对名称
    "period": "1m"          //行情周期，请参阅：$period
}
```
推送格式：  
历史对象集合，请参阅：[$History][$History]，示例如下：

``` javascript
{
    "code": 0,
    "data":[
        $History	// 历史数据单元
    ]
}
```



### 逐笔成交数据

Topic URI：**/v1/deal_list**  
订阅格式：

| 参数名         | 类型  | 说明          | 是否必需 |
| ------------- | :-----|:------------- | :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| size | 整型 | 结果集长度 | 是 |

示例如下：

``` javascript
{
    "action": "subscribe",
    "pair": "ETH_BTC",		//交易交易对名称
    "size": 10            	//初始数据集大小，订阅后推送结果集大小由成交频率决定
}
```
推送格式：  
成交对象集合，请参阅：[$Deal][$Deal]，示例如下：

``` javascript
{
    "code": 0,
    "data":[
        $Deal,
        $Deal,
        ...
        $Deal
    ]
}
```



### 单个交易对买卖双方数据

Topic URI：**/v1/handicap**  
订阅格式：

| 参数名         | 类型        | 说明 | 是否必需 |
| ------------- |:------------- | :-----| :-----:|
| pair | 字符串 | 交易对名称 | 是 |
| size | 整型 | 结果集长度 | 是 |
| offset | 整型 | 浮点位偏移量，请参阅：[$Offset][$Offset] | 是 |
| accuracy | 整型 | 统计精度，请参阅：[$Accuracy][$Accuracy] | 是 |

示例如下：
``` javascript
{
    "action": "subscribe",
    "pair": "ETH_BTC",      //交易交易对名称
    "size": 10,             //最大买卖档数，可选：5、10、20，默认为：10
    "offset": 0,            //浮点位偏移量，请参阅：$Offset
    "accuracy": 1           //统计精度，请参阅：$Accuracy
}
```
推送格式：

| 参数名         | 类型  | 说明          |
| :------------ | :-----|:------------- |
| buy | 数组 | 买方订单档位集合，请参阅[$OrderLite][$OrderLite] |
| sell | 数组 | 买方订单档位集合，请参阅[$OrderLite][$OrderLite] |

示例如下：
``` javascript
{
    "code": 0,
    "data":{
        "buy":[           	// 买方
            $OrderLite,		// 简化订单数据单元
            ...
            $OrderLite
        ],
        "sell":[          	// 卖方
            $OrderLite,		// 简化订单数据单元
            ...
            $OrderLite
        ]
    }
}
```

[$Period]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#周期参数
[$Accuracy]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#浮点数末位保留精度
[$Offset]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#浮点位偏移量
[$Deal]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#成交数据单元
[$Order]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#订单数据单元
[$OrderLite]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#简化订单数据单元
[$History]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#历史数据单元
[$StatusCode]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#状态码



