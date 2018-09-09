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

## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|_**instrument_identifier**_|String|The unique identifier for the instrument which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.|
|  **_from_**  | number |The from time in unix timestamp|
|  **_to_**  | number |The from time in unix timestamp|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|max|number|The maximum number of records to be fetched|
### callback
The call back function to get the response. In the example it is _**show_historical_tick(response)**_.

# getHistoricalOHLC(param,callback)
To get the historical ohlc data use the function_** getHistoricalOHLC(param,callback)**_.
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
     wsclient.getHistoricalOHLC({
      exchange: "NSE",
      instrument_identifier:"SBIN",
      periodicity:CONSTANTS.DAY,
      from:Math.round(((new Date("2018-08-09").getTime())/1000)),
      to: Math.round(Date.now()/1000)
    },show_historical_ohlc);
  }
}
//
function show_historical_ohlc(response){
  console.log("\n\n*****HISTORICAL OHLC*****\n\n");
   console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NSE","InstrumentIdentifier":"SBIN","From":1536019200,"To
":1536477902,"Max":0,"Periodicity":"DAY","Period":0,"MessageType":"GetHistory"},
"Result":[{"LastTradeTime":1536280200,"QuotationLot":1,"TradedQty":23716678,"Ope
nInterest":0,"Open":295.9,"High":295.9,"Low":289.45,"Close":291.65},{"LastTradeT
ime":1536193800,"QuotationLot":1,"TradedQty":18001336,"OpenInterest":0,"Open":29
8.0,"High":299.85,"Low":294.5,"Close":296.45},{"LastTradeTime":1536107400,"Quota
tionLot":1,"TradedQty":22922686,"OpenInterest":0,"Open":296.5,"High":298.85,"Low
":290.4,"Close":296.55},{"LastTradeTime":1536021000,"QuotationLot":1,"TradedQty"
:42859084,"OpenInterest":0,"Open":306.8,"High":307.45,"Low":295.45,"Close":296.4
}],
"MessageType":"HistoryOHLCResult"}
```