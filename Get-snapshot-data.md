# getSnapshot(param,callback)
To get last snapshot of Multiple Symbols (max 25 instruments in single call) use the function _**getSnapshot(param,callback**_).

_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getSnapshot({
      exchange: "NSE",
      instrument_identifiers:["SBIN","INFY","BEPL"],
      periodicity: CONSTANTS.HOUR,
      period:1
    },show_snapshot_quote);
  }
}
//
function show_snapshot_quote(response){
  console.log("\n\n*****SNAPSHOT QUOTE ARRAY*****\n\n");
   console.log(response);
}
```
## Sample Response
```json
{
"Result":[
{"InstrumentIdentifier":"BEPL","Exchange":"NSE","LastTradeTime":15363
09000,"TradedQty":46846,"OpenInterest":0,"Open":125.65,"High":126.9,"Low":125.5,
"Close":126.4},
{"InstrumentIdentifier":"SBIN","Exchange":"NSE","LastTradeTime":1
536309000,"TradedQty":5417972,"OpenInterest":0,"Open":291.1,"High":292.8,"Low":2
89.5,"Close":292.4},
{"InstrumentIdentifier":"INFY","Exchange":"NSE","LastTradeTi
me":1536309000,"TradedQty":651205,"OpenInterest":0,"Open":732.25,"High":733.65,"
Low":730.55,"Close":731.45}],
"MessageType":"SnapshotResult"
}
```