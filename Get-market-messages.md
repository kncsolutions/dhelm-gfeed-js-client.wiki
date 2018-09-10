## getMarketMessage(param,callback)
To get the last messages (Market Messages) related to the selected exchange  call the function _**getMarketMessage(param,callback)**_.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getMarketMessage({
      exchange: "NFO"
    },show_market_message);
  }
}
//
function show_market_message(response){
  console.log("\n\n*****MARKET MESSAGE*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NFO","MessageType":"GetMarketMessages"},"Result":[{"Serv
erTime":1536314399,"SessionID":0,"MarketType":"Normal Market Close","MessageType
":"MarketMessagesItemResult"}],"MessageType":"MarketMessagesResult"}
```
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
### callback
The call back function to get the response. In the example it is _**show_market_message(response)**_.
