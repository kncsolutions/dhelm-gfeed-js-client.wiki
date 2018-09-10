## subscribeRealTimeSnapshot(param,callback)
Returns  data at snapshot periodicity.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
     wsclient.subscribeRealTimeSnapshot({
      exchange: "NSE",
      instrument_identifier:"SBIN",
      periodicity:CONSTANTS.MINUTE
    },show_realtime_snapshot_result);
  }
}
//
function show_realtime_snapshot_result(response){
  console.log("\n\n*****REALTIME SNAPSHOT RESULT*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Exchange":"NSE","InstrumentIdentifier":"SBIN","Periodicity":"MINUTE","LastTrad
eTime":1536559380,"TradedQty":58767,"OpenInterest":0,"Open":290.4,"High":290.4,"
Low":289.95,"Close":290.15,"MessageType":"RealtimeSnapshotResult"}
```
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|_**instrument_identifier**_|String|The unique identifier for the instrument which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.|
|**_periodicity_** |String|The peridocity.Valid value is either "MINUTE" or "HOUR".|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**unsubscribe**_|boolean|Pass true to unsubscribe|
### callback
The call back function to get the response. In the example it is _**show_realtime_snapshot_result**_.