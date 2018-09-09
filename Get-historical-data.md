# getHistoricalTick(param,callback)
To get historical tick data use the function _**getHistoricalTick(param,callback)**_.
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getHistoricalTick({
      exchange: "NSE",
      instrument_identifier:"SBIN",
      from:Math.round(((new Date("2018-08-08").getTime())/1000)),
      to: Math.round(Date.now()/1000)
    },show_historical_tick);
  }
}
//
function show_historical_tick(response){
  console.log("\n\n*****HISTORICAL TICK*****\n\n");
   console.log(response);
}
```
## Sample Response
```json
```