
# getInstrumentsOnSearch(param,callback)
To search the instruments with keyword, there is _**getInstrumentsOnSearch(param,callback)**_ method, which on successful execution will return the list of instruments(max 20) matching the search keyword.<br/>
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
      exchange: "NFO",
      search_word:"NIF"
    },show_instruments_on_search);
  }
}
//
function show_instruments_on_search(response){
  console.log("\n\n*****LIST OF INSTRUMENTS ON SEARCH*****\n\n");
   console.log(response);
}
```
_**Sample response**_<br/>
```json
{
"Request":{
"Exchange":"NFO",
"Search":"NIF",
"MessageType":"GetInstrumentsOnSearch"
},
"Result":[
{"Identifier":"OPTIDX_NIFTY_28DEC2017_CE_10000","Name":"OPTIDX","Expiry":"28Dec2017","StrikePrice":10000.0,"Product":"NIFTY","PriceQuotationUnit":"","OptionType":"CE","ProductMonth":"28Dec2017","UnderlyingAsset":"","UnderlyingAssetExpiry":"","IndexName":""}
{"Identifier":"OPTIDX_NIFTY_28DEC2017_PE_8500","Name":"OPTIDX","Expiry":"28Dec2017","StrikePrice":8500.0,"Product":"NIFTY","PriceQuotationUnit":"","OptionType":"PE","ProductMonth":"28Dec2017","UnderlyingAsset":"","UnderlyingAssetExpiry":"","IndexName":""}
],
"MessageType":"InstrumentsOnSearchResult"
}
```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
|  **_search_word_**  | String |The search key word|
