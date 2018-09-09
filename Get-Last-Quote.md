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
"Exchange":"NFO",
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
|instrument_identifier|String|The unique identifier for the instrument which you get from the responses of either [getInstruments(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange) or [getInstrumentsOnSearch(param,callback)](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Search-instruments-with-keyword) functions.|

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
{"Exchange":"NSE","InstrumentIdentifier":"BEPL","LastTradeTime":1508320899,"ServerTime":1508320899,"AverageTradedPrice":43.81,"BuyPrice":43.2,"BuyQty":36000,"Close":44.75,"High":44.6,"Low":43.0,"LastTradePrice":43.2,"LastTradeQty":0,"Open":44.35,"OpenInterest":50052000,"QuotationLot":1.0,"SellPrice":43.3,"SellQty":24000,"TotalQtyTraded":12864000,"Value":563571840.0,"PreOpen":false,"MessageType":"LastQuoteResult"},
{"Exchange":"NSE","InstrumentIdentifier":"X1_25Jun2015_XX_X","LastTradeTime":1508320899,"ServerTime":1508320899,"AverageTradedPrice":43.81,"BuyPrice":43.2,"BuyQty":36000,"Close":44.75,"High":44.6,"Low":43.0,"LastTradePrice":43.2,"LastTradeQty":0,"Open":44.35,"OpenInterest":50052000,"QuotationLot":1.0,"SellPrice":43.3,"SellQty":24000,"TotalQtyTraded":12864000,"Value":563571840.0,"PreOpen":false,"MessageType":"LastQuoteResult"}
],
"MessageType":"LastQuoteArrayResult"
}
```