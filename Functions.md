You have a list of functions to get corresponding responses for different requests. The responses will be passed through callback.
##### Table of Contents 
1. [Get Exchanges](#getExchanges(callback))
2. [Get Instruments on Search](#getInstrumentsOnSearch(param,callback))
### getExchanges(callback)
**Example:**
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getExchanges(showexchanges);
  }
}
//example callback function for getExchanges
function showexchanges(response){
   console.log("\n\n*****LIST OF EXCHANGES*****\n\n");
   console.log(response);
}
```
### Sample Response
```json
{
"Result":[
{"Value":"MCX"},
{"Value":"NFO"},
{"Value":"NSE"}
],
"MessageType":"ExchangesResult"
}
```
[[Go to Top]](#table-of-contents)
### getInstrumentsOnSearch(param,callback)