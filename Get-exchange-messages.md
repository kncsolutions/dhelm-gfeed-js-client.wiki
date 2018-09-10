## getExchangeMessage(param,callback)
To get the last messages (Exchange Messages) related to the selected exchange  call the function _**getExchangeMessag(param,callback)**_.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getExchangeMessage({
      exchange: "NFO"
    },show_market_message);
  }
}
//
function show_exchange_message(response){
  console.log("\n\n*****Exchange MESSAGE*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{
"Request":{
"Exchange":"NFO",
"MessageType":"GetExchangeMessages"
},
"Result":[
{"ServerTime":1391822398,"Identifier":"Market","Message":"Members are requested to note that ...","MessageType":"ExchangeMessagesItemResult"},
{"ServerTime":1391822399,"Identifier":"Market","Message":"2013 shall be levied subsequently.","MessageType":"ExchangeMessagesItemResult"}
],
"MessageType":"ExchangeMessagesResult"
}
```
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
### callback
The call back function to get the response. In the example it is _**show_exchange_message(response)**_.
