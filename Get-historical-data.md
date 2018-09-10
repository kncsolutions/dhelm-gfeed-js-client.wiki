# getHistoricalTick(param,callback)
To get historical tick data use the function _**getHistoricalTick(param,callback)**_.<br/>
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
{"LastTradeTime":1536205500,"LastTradePrice
":298.0,"QuotationLot":1,"TradedQty":0,"OpenInterest":0,"BuyPrice":298.1,"BuyQty
":2980,"SellPrice":298.45,"SellQty":1835},{"LastTradeTime":1536205500,"LastTrade
Price":299.0,"QuotationLot":1,"TradedQty":0,"OpenInterest":0,"BuyPrice":298.1,"B
uyQty":2980,"SellPrice":298.45,"SellQty":1835},{"LastTradeTime":1536205500,"Last
TradePrice":298.1,"QuotationLot":1,"TradedQty":0,"OpenInterest":0,"BuyPrice":298
.1,"BuyQty":2980,"SellPrice":298.45,"SellQty":1835},{"LastTradeTime":1536205500,
"LastTradePrice":298.0,"QuotationLot":1,"TradedQty":34510,"OpenInterest":0,"BuyP
rice":298.1,"BuyQty":2980,"SellPrice":298.45,"SellQty":1835}],
"MessageType":"HistoryTickResult"}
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
|_**max**_|number|The maximum number of records to be fetched|
### callback
The call back function to get the response. In the example it is _**show_historical_tick(response)**_.

# getHistoricalOHLC(param,callback)
To get the historical ohlc data use the function_** getHistoricalOHLC(param,callback)**_.<br/>
_**Example:**_<br/>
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
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|_**instrument_identifier**_|String|The unique identifier for the instrument which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.
|_**periodicity**_|String|Valid values are from "HOUR"."MINUTE"."DAY","WEEK", or "MONTH".|
|  **_from_**  | number |The from time in unix timestamp|
|  **_to_**  | number |The from time in unix timestamp|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**max**_|number|The maximum number of records to be fetched|
### callback
The call back function to get the response. In the example it is _**show_historical_ohlc(response)**_.