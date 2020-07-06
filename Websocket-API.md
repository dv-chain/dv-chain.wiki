### API key

For connecting to dvotc websocket you need and API key and Secret which should be created in dv otc website under the account section.

### WS URL Format

```wss://demo.dvchain.co/websocket?apikey=YOUR_API_KEY&timestamp=UNIX_TIMESTAMP_IN_MILLIS&timewindow=TIMEWINDOW_FOR_CONNECTION&signature=HMAC_OF_PARAMS```

```YOUR_API_KEY```
API Key generated in DVOTC web app

```UNIX_TIMESTAMP_IN_MILLIS```
Timestamp in millisecons

```TIMEWINDOW_FOR_CONNECTION```
Time window in milliseconds before which the connection should be established from the timestamp provided.

```HMAC_OF_PARAMS```
The base64 encoded HMAC SHA256 signature using your secret generated from the dvotc webapp for the parameters provided in the following format urlencoded(base64(hmac256(concat(apikey,timestamp,timewindow)))

### Message Format

All messages are sent as JSON string. All message should have the following fields.

```
{
type : "type of message", //Supported are subscribe, unsubscribe, ping, request
topic: "", //Subscription topic, for example BTC/USD for price feed
event : "", //Event subscribing too, example: prices or unique id which will be echoed back in case of request type
data : "", //This is the body of message which contains more details if available
}

```

#### Subscription Message

```
{
 type: "subscribe",
 topic: "BTC/USD",
 event: "prices",
 data : {}
}
```

#### Request Message

Here is a sample request message to get the available tickers.

```
{
 type : "request",
 event: "some unique identifier to get match the response for this request",
 topic: "availabletickers",
 data : {}
}
```
The response for the above request will be

```
{
  "type": "response",
  "topic": "availabletickers",
  "event": "same unique identifier sent with the request",
  "data": [
    "BTC/USD",
    "BTC/CAD",
    "BTC/USDT"
  ]
}
```