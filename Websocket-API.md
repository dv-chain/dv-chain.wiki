### API key

For connecting to dvotc websocket you need and API key and Secret which should be created in dv otc website under the account section.



### WS URL Format

For connecting to sandbox use ```wss://sandbox.trade.dvchain.co/websocket``` and for connecting to live use ```wss://trade.dvchain.co/websocket```.

For authentication, you should be pass in the following headers

```
DV-API-KEY=YOUR_API_KEY
DV-TIMESTAMP=UNIX_TIMESTAMP_IN_MILLIS
DV-TIMEWINDOW=TIMEWINDOW_FOR_CONNECTION
DV-SIGNATURE=HMAC_OF_DV_HEADER
```
where 
| key | description|
|---|---|
|```YOUR_API_KEY```|API Key generated in DVOTC web app|
|```UNIX_TIMESTAMP_IN_MILLIS```|Timestamp in milliseconds|
|```TIMEWINDOW_FOR_CONNECTION```|Time window in milliseconds before which the connection should be established from the timestamp provided.|
|```HMAC_OF_DV_HEADER```|The base64 encoded HMAC SHA256 signature using your secret generated from the dvotc webapp for the parameters provided in the following format base64(hmacsha256(concat(apikey,timestamp,timewindow))|

Below is a sample example for generating signature in a linux

It is a 3 step process

1. Generating the signing message by concatenating apikey,timestamp and timewindow. (90400a77-ae57-4921-b2b9-cf390f2b091f159406360147620000)
2. Generating hmac sha256 hash.
3. Base64 encode the hash to generate the dv signature.

```
[linux]$ echo -n "90400a77-ae57-4921-b2b9-cf390f2b091f159406360147620000" | openssl dgst -binary -sha256 -hmac "ab064065dde744f95b2d5d66415fd5ad" | openssl base64
dCcKftcxcXq+iI90nbnc/1PgOoK5/C59fAhqBWApJzo=
``` 
where 

|value	|description||
|---	|---	|---|
|90400a77-ae57-4921-b2b9-cf390f2b091f|API KEY   	| Obtained from the dvotc webapp|
|1594063601476|timestamp   	| Current timestamp|
|20000|timewindow|Timewithin this connection should be established|
|ab064065dde744f95b2d5d66415fd5ad|secret key|Obtained from the dvotc webapp|
|dCcKftcxcXq+iI90nbnc/1PgOoK5/C59fAhqBWApJzo=|Generated signature|



For using hmac in different programming languages see https://github.com/danharper/hmac-examples

We recommend sending protobuf messages on the binary websocket rather than the following text based messages.

The proto file is located at https://github.com/dv-chain/dv-chain/blob/master/websocket.proto and the connection url for the websocket is ```wss://sandbox.trade.dvchain.co/ws```

### Message Format (Text based websocket is deprecated, use the binary format above)

All messages are sent as JSON string. All message should have the following fields.

```
{
  type : "type of message", //Supported are subscribe, unsubscribe, request-response, ping-pong, info, error
  topic: "", //Subscription topic, for example BTC/USD for price feed
  event : "", //Event subscribing too, example: prices or unique id which will be echoed back in case of 
  request type
  data : "", //This is the body of message which contains more details if available
}

```

#### Subscription Message

Subscription message subscribes to events that are streamed to the client, it can be prices, order updates, batch creation. Below is a sample request for subscribing to price events.

```
{
 type: "subscribe",
 topic: "BTC/USD",
 event: "levels",
 data : {}
}
```

Below is a sample event for price feed

```
{
  "type": "subscribe",
  "topic": "BTC/USD",
  "data": {
    "levels": [
      {
        "sellPrice": 9307.53,
        "buyPrice": 9316.84,
        "maxQuantity": 2.684655443454568
      },
      {
        "sellPrice": 9306.29,
        "buyPrice": 9317.44,
        "maxQuantity": 8.0542423532883
      }
    ],
    "lastUpdate": 1594056228,
    "quoteId": "51a1d123-6642-4704-83f7-24b253a9d45a",
    "market": "BTC/USD"
  },
  "event": "levels"
}
```

#### Request Message

Here is a sample request message to get the available tickers.

```
{
 type : "request-response",
 event: "some unique identifier to get match the response for this request",
 topic: "availablesymbols",
 data : {}
}
```
The response for the above request will be

```
{
  "type": "request-response",
  "topic": "availablesymbols",
  "event": "same unique identifier sent with the request",
  "data": [
    "BTC/USD",
    "BTC/CAD",
    "BTC/USDT"
  ]
}
```

#### Ping message

It is recommended to send a ping message every few mins to ensure the connection is active and there is no back pressure. A sample ping message is shown below.

```
{ 
  type : "ping-pong",
  event: "1594057596919", //whatever sent is echoed back
  topic: "whatever sent is echoed back",
  data: {}
}
```
Below is the pong
```
{ 
  type : "ping-pong",
  event: "1594057596919", 
  topic: "whatever sent is echoed back",
  data: {}
}
```

#### Place Order Message

```
{ 
  type : "request-response",
  event: "1a272103-8a9a-454f-8d68-c5203302ff9d", 
  topic: "createorder",
  data: {
    quoteId: "1a272103-8a9a-454f-8d68-c5203302ff9d",
    orderType: "MARKET", //or LIMIT (limit order do not require the quoteId)
    asset : "BTC",
    counterAsset: "USD",
    price : "125423",
    limitPrice : "only for limit orders",
    qty: "0.00045",
    side : "Buy",
    clientTag : "SOME CLIENT TAG",
  }
}
```

#### Get a trade using id, clientTag, tradeKey(quoteId)

Request for getting the status of trades, multiple values for each can be seperated by ','
```
    {
        type : 'request-response',
        topic: 'tradestatus',
        event: "some-uuid-for-matching-response",
        data : {
            ids: 'e1a2619e-9cdf-4383-9fd4-75c16f2cda26',
            tradeKeys: 'e1a2619e-9cdf-4383-9fd4-75c16f2cda26',
            clientTags: 'e1a2619e-9cdf-4383-9fd4-75c16f2cda26'
        }
    };
```

Response received will be the array of trades.

```
{
  "type": "request-response",
  "topic": "tradestatus",
  "event": "some-uuid-for-matching-response",
  "data": [
    {
      "_id": "2fcdf4ae-6e82-43a1-bac2-ab0230731920",
      "createdAt": "2021-11-03T13:24:02.717Z",
      "price": 100000,
      "quantity": 10,
      "side": "Sell",
      "user": {
        "_id": "24c98051-02de-472b-be19-6e66bad0cd7e",
        "firstName": "Anand",
        "lastName": "Aravindan"
      },
      "asset": "BTC",
      "counterAsset": "USD",
      "status": "Complete",
      "updatedAt": "2021-11-03T13:24:02.717Z",
      "filledAt": "2021-11-03T13:24:02.717Z"
    }
  ]
}
```

#### Get Limits/Balances

Request for getting the unsettled position

```
{ 
  type : "request-response",
  event: "some_id_to_match_response", 
  topic: "limits",
  data: {}
}
```

Response received for the limits topic.

```
{
  "type": "request-response",
  "event": "some_id_to_match_response",
  "topic": "limits",
  "data": {
    "assets": [
      {
        "asset": "BTC",
        "maxSell": 0.005,
        "maxBuy": 0.005,
        "position": 0.00000502
      },
      {
        "asset": "USD",
        "maxSell": 87.17,
        "maxBuy": 87.17,
        "position": 0.0249941614
      },
      {
        "asset": "ETH",
        "maxSell": 0.05,
        "maxBuy": 0.05,
        "position": 0
      },
      {
        "asset": "DAI",
        "maxSell": 10,
        "maxBuy": 10,
        "position": 0
      },
      {
        "asset": "EUR",
        "maxSell": 87.17,
        "maxBuy": 87.17,
        "position": 0
      },
      {
        "asset": "GBP",
        "maxSell": 87.17,
        "maxBuy": 87.17,
        "position": 0
      },
      {
        "asset": "BAT",
        "maxSell": 0,
        "maxBuy": 0,
        "position": 0
      }
    ],
    "usdBalance": 0.0249941614
  }
}
```
### Cancelling Orders

Request to cancel order
```
{
  "type": "request-response",
  "event": "some_id_to_match_response",
  "topic": "cancelorder/:id",
  "data": {}
}
```

Response received for cancel roder

```
{
  "type": "request-response",
  "event": "some_id_to_match_response",
  "topic": "cancelorder/b37c896a-1905-448c-aeef-fc1e8967c7a6",
  "data": {
    "message": "Order successfully cancelled."
  }
}
```

### Subscribing to order changes

All order updates are sent to order/ channel, to subscribe to order updates. Below is an example subscription message.

```
{
 type: "subscribe",
 topic: "order/#", //Available topics are order/Cancelled, order/Complete, order/Open, order/#(everthing)
 event: "order-updates",
 data : {}
}
```

The update event will contain the order details.

```
{
 type : "subscribe",
 topic : "order/Complete",
 event: "order-updates",
 data : {
  "_id": "e267c513-0b7a-4826-b683-f9ac004f6938",
  "createdAt": "2020-07-17T20:22:20.687Z",
  "limitPrice": "35522.30287233",
  "price": 35532.26787233,
  "quantity": 1.000357441005884,
  "side": "Sell",
  "user": {
    "_id": "5cd07738b861c31e3bd61467",
    "firstName": "USER",
    "lastName": ""
  },
  "asset": "ETH",
  "counterAsset": "USDT",
  "status": "Complete",
  "clientTag": null
 }
}
```


### Subscribing to Notifications

Notifications subscribed will be pushed through Websocket if registered through your preferences.

Below is an example subscription for a notification.

```
{"type":"subscribe","event":"notifications","topic":"LIMIT_CHANGED"} 
// Allowed topics are LIMIT_CHANGED, LIMIT_REACHED_80, IMIT_REACHED_95, BATCH_CREATED, SETTLEMENT_ADDED, BATCH_SETTLED, LOGIN, ORDER_CREATED, ORDER_CANCELLED, ORDER_FILLED
```

Below are the sample for LIMIT_REACHED and ORDER_FILLED response.

```
{
  "type": "subscribe",
  "event": "notifications",
  "topic": "LIMIT_REACHED_80",
  "data": {
    "asset": "USD",
    "unsettled": 87156.9,
    "buyMax": 100000,
    "sellMax": 100000,
    "message": "You have reached 80% of your max unsettled buy limit for asset USD",
    "user": {
      "companyName": null,
      "uuid": "69c2a0e7-b82c-42ee-821f-5d9097a31823"
    },
    "userName": "EXTERNAL",
    "userEmail": "testexternaluser@test.com",
    "text": "You have reached 80% of your max unsettled buy limit for asset USD for the account testexternaluser@test.com"
  }
}
```

```
{
  "type": "subscribe",
  "event": "notifications",
  "topic": "ORDER_FILLED",
  "data": {
    "_id": "4d8d2744-46e7-4609-b33f-0bc83b169be9",
    "createdAt": "2021-07-26T14:35:31.850Z",
    "filledAt": "2021-07-26T14:35:31.850Z",
    "limitPrice": null,
    "price": 0.65233,
    "quantity": 1.5329664,
    "side": "Sell",
    "user": {
      "_id": "b0e81c77-b78c-43c3-bbd1-006fd7026331",
      "firstName": "Anand",
      "lastName": "Test"
    },
    "asset": "XRP",
    "counterAsset": "USD",
    "status": "Complete",
    "source": "UI",
    "clientTag": null
  }
}
```

### Reconnect Message

During our deployments and while re balancing websocket load we send a reconnect event which should be used to reconnect to other instances which helps avoid missing notifications messages.

```
{
  "type": "info",
  "event": "reconnect",
  "topic": "",
  "data": {
    "message": "Server instance rebooting in a few seconds, disconnect and reconnect to other available instances"
  }
}
```