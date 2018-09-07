To get the list of subscribed exchanges you have getExchnages function.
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
