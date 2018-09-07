To search the instruments with keyword, there is _**getInstrumentsOnSearch**_ method, which on successful execution will return the list of instruments(max 20) matching the search keyword.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
   wsclient.getInstrumentsOnSearch({
      exchange: "NSE",
      search_word:"SBIN"
    },show_instruments_on_search);
  }
}
//
function show_instruments_on_search(response){
  console.log("\n\n*****LIST OF INSTRUMENTS ON SEARCH*****\n\n");
   console.log(response);
}
```