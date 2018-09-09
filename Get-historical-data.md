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
{
"Result":[
......................................
{"LastTradeTime":1534465800,"QuotationLot":1,"TradedQty":219311
34,"OpenInterest":0,"Open":295.0,"High":302.7,"Low":294.05,"Close":302.1},{"Last
TradeTime":1534379400,"QuotationLot":1,"TradedQty":31083900,"OpenInterest":0,"Op
en":293.5,"High":298.4,"Low":290.25,"Close":292.7},{"LastTradeTime":1534206600,"
QuotationLot":1,"TradedQty":25294933,"OpenInterest":0,"Open":296.7,"High":298.95
,"Low":293.35,"Close":294.9},{"LastTradeTime":1534120200,"QuotationLot":1,"Trade
dQty":58127432,"OpenInterest":0,"Open":296.0,"High":302.8,"Low":291.1,"Close":29
4.15},{"LastTradeTime":1533861000,"QuotationLot":1,"TradedQty":111510771,"OpenIn
terest":0,"Open":317.65,"High":326.4,"Low":300.5,"Close":304.45},{"LastTradeTime
":1533774600,"QuotationLot":1,"TradedQty":46464355,"OpenInterest":0,"Open":312.9
5,"High":319.85,"Low":310.15,"Close":317.4}],
"MessageType":"HistoryOHLCResult"}
```