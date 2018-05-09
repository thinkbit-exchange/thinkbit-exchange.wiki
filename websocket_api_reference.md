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
