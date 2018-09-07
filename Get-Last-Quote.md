# getLastQuote(param,callback)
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