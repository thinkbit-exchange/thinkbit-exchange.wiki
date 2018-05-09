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

[$Period]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#周期参数
[$Accuracy]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#浮点数末位保留精度
[$Offset]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#浮点位偏移量
[$Deal]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#成交数据单元
[$Order]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#订单数据单元
[$OrderLite]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#简化订单数据单元
[$History]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#历史数据单元
[$StatusCode]: https://github.com/thinkbit-exchange/thinkbit-exchange/wiki/dataformat_reference#状态码
