## subscribeRealTime(param,callback)
Returns market data every tick.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
     wsclient.subscribeRealTime({
      exchange: "NSE",
      instrument_identifier:"SBIN"
    },show_realtime_result);
  }
}
//
function show_realtime_result(response){
  console.log("\n\n*****REALTIME RESULT*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Exchange":"NSE","InstrumentIdentifier":"SBIN","LastTradeTime":1536558991,"Serv
erTime":1536558991,"AverageTradedPrice":291.31,"BuyPrice":290.15,"BuyQty":5441,"
Close":291.65,"High":293.25,"Low":289.15,"LastTradePrice":290.2,"LastTradeQty":3
23,"Open":290.65,"OpenInterest":0,"QuotationLot":0.0,"SellPrice":290.3,"SellQty"
:551,"TotalQtyTraded":7422459,"Value":2162236531.29,"PreOpen":false,"MessageType
":"RealtimeResult"}
```
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|_**instrument_identifier**_|String|The unique identifier for the instrument which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.|
**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**unsubscribe**_|boolean|Pass true to unsubscribe|
### callback
The call back function to get the response. In the example it is _**show_realtime_result(response)**_.