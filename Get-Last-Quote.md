# Get last quote of a single instrument.
## getLastQuote(param,callback)
To get detailed information about last quote call the function **getLastQuote(param,callback)**.<br/>

_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getLastQuote({
      exchange: "NSE",
      instrument_identifier:"SBIN"
    },show_last_quote);
  }
}
//
//
function show_last_quote(response){
  console.log("\n\n*****LAST QUOTE*****\n\n");
   console.log(response);
}
```
## Sample Response
```json
{
"Exchange":"NSE",
"InstrumentIdentifier":"SBIN",
"LastTradeTime":1508320899,
"ServerTime":1508320899,
"AverageTradedPrice":243.81,
"BuyPrice":243.2,
"BuyQty":36000,
"Close":244.75,
"High":244.6,
"Low":243.0,
"LastTradePrice":243.2,
"LastTradeQty":0,
"Open":244.35,
"OpenInterest":50052000,
"SellPrice":243.3,
"SellQty":24000,
"TotalQtyTraded":12864000,
"Value":563571840.0,
"PreOpen":false,
"MessageType":"LastQuoteResult"
}
```
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|_**instrument_identifier**_|String|The unique identifier for the instrument which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.|

### callback
The call back function to get the response. In the example it is _**show_last_quote(response)**_.

# Get last quote of multiple instruments.
## getLastQuoteArray(param,callback)
To get last quotes of multiple instruments in a single call use the function **getLastQuoteArray(param,callback)**.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getLastQuoteArray({
      exchange: "NSE",
      instrument_identifiers:["SBIN","INFY","BEPL"],
    },show_last_quote_array);
  }
}
//
//
function show_last_quote_array(response){
  console.log("\n\n*****LAST QUOTE ARRAY*****\n\n");
   console.log(response);
}
```
### Sample Response
```json

{
"Result":[
{"Exchange":"NSE","InstrumentIdentifier":"SBIN","LastTradeTime":15363
16145,"ServerTime":1536316145,"AverageTradedPrice":291.74,"BuyPrice":0.0,"BuyQty
":0,"Close":291.65,"High":295.9,"Low":289.45,"LastTradePrice":291.65,"LastTradeQ
ty":0,"Open":295.9,"OpenInterest":0,"QuotationLot":1.0,"SellPrice":291.65,"SellQ
ty":30531,"TotalQtyTraded":23716678,"Value":6919103639.72,"PreOpen":false,"Messa
geType":"LastQuoteResult"},
{"Exchange":"NSE","InstrumentIdentifier":"INFY","Last
TradeTime":1536316142,"ServerTime":1536316142,"AverageTradedPrice":730.95,"BuyPr
ice":732.8,"BuyQty":3128,"Close":732.8,"High":735.15,"Low":723.8,"LastTradePrice
":732.8,"LastTradeQty":0,"Open":734.35,"OpenInterest":0,"QuotationLot":1.0,"Sell
Price":0.0,"SellQty":0,"TotalQtyTraded":6510605,"Value":4758926724.75,"PreOpen":
false,"MessageType":"LastQuoteResult"},
{"Exchange":"NSE","InstrumentIdentifier":
"BEPL","LastTradeTime":1536315602,"ServerTime":1536315601,"AverageTradedPrice":1
25.92,"BuyPrice":0.0,"BuyQty":0,"Close":126.35,"High":127.4,"Low":124.6,"LastTra
dePrice":126.35,"LastTradeQty":0,"Open":127.0,"OpenInterest":0,"QuotationLot":1.
0,"SellPrice":126.35,"SellQty":9,"TotalQtyTraded":242004,"Value":30473143.68,"Pr
eOpen":false,"MessageType":"LastQuoteResult"}],
"MessageType":"LastQuoteArrayResult"
}
```
## Parameter details
### param
**Mandatory fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|_**instrument_identifiers**_|String array|The unique identifiers for the instruments which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.|

### callback
The call back function to get the response. In the example it is _**show_last_quote_array(response)**_.