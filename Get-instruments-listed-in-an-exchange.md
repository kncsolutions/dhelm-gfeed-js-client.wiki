# getInstruments(param,callback)
To get the list of all the instruments listed in an exchange use the method **getInstruments(param,callback)**.<br/>
**A word of caution is that,** when calling this method it is going to dump really huge data set which might sometimes become difficult to handle. So, use this method only when necessary.<br/>

_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
   wsclient.getInstruments({
      exchange: "NFO"
    },show_instruments);
  }
}
//example callback function for getInstrumentTypes
function show_instrument_types(response){
  console.log("\n\n*****INSTRUMENT TYPES*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{
"Request":{
"Exchange":"NFO",
"MessageType":"GetInstruments"
},
"Result":[
{"Identifier":"OPTIDX_NIFTY_28DEC2017_CE_10000","Name":"OPTIDX","Expiry":"28Dec2017","StrikePrice":10000.0,"Product":"NIFTY","PriceQuotationUnit":"","OptionType":"CE","ProductMonth":"28Dec2017","UnderlyingAsset":"","UnderlyingAssetExpiry":"","IndexName":""}
{"Identifier":"OPTIDX_NIFTY_28DEC2017_PE_8500","Name":"OPTIDX","Expiry":"28Dec2017","StrikePrice":8500.0,"Product":"NIFTY","PriceQuotationUnit":"","OptionType":"PE","ProductMonth":"28Dec2017","UnderlyingAsset":"","UnderlyingAssetExpiry":"","IndexName":""}
..........................
...........................
],
"MessageType":"InstrumentsResult"
}
```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|

**Optional parameters:**

| Parameter Name | Type | Description|
|:---|:---|:---|
|  **_instrument_type_**  | String |  Name of Supported InstrumentType.E.g. FUTIDX.|
|  **_product_**  | String |  Name of Supported Product..E.g. BANKNIFTY.|
|  **_param.expiry_**  | String |  Value of Supported Expiry..E.g. 30AUG2018.|
|  **_optiontype_**  | String |  Name of the option type..E.g. CE.|
|  **_strikeprice_**  | String |  String representation of the strike price..|