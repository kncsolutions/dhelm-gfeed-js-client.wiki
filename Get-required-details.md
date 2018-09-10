To extract  data in filtered way, certain details are necessary. E.g. to extract the listed instruments for an exchange in a filtered way, you have to pass certain [optional parameters]https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange#parameter-details).<br/>
In this section, the guidelines to extract the valid values for optional parameters is described.<br/>
##### Table of Contents 
1. [Get Instrument Types](#get-instrument-types)
2. [Get Products](#get-products)
3. [Get Expiry Dates](#get-expiry-dates)
4. [Get Option Types](#get-option-types)
5. [Get Strike Prices](#get-strike-prices)
## Get Instrument Types
### getInstrumentTypes(param,callback)
The instruments listed in an exchange might have **instrument type ** associated with it.E.g. _**OPTIDX, FUTIDX**_. To get the list of valid instrument types use the function _**getInstrumentTypes(param,callback)**_.

_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
   wsclient.getInstrumentTypes({
      exchange: "NFO",
      },show_instrument_types);
  }
}
//
function show_instruments(response){
  console.log("\n\n*****LIST OF INSTRUMENTS ON SEARCH*****\n\n");
   console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NFO","MessageType":"GetInstrumentTypes"},"Result":[{"Val
ue":"FUTIDX"},{"Value":"FUTIVX"},{"Value":"FUTSTK"},{"Value":"OPTIDX"},{"Value":
"OPTSTK"}],"MessageType":"InstrumentTypesResult"}
request: *****{"MessageType":"GetProducts","Exchange":"NFO"}*****
request: *****{"MessageType":"GetExpiryDates","Exchange":"NFO","InstrumentType":
"FUTIDX","Product":"BANKNIFTY"}*****
{"Request":{"Exchange":"NFO","InstrumentType":"FUTIDX","Product":"BANKNIFTY","Me
ssageType":"GetExpiryDates"},"Result":[{"Value":"25OCT2018"},{"Value":"27SEP2018
"},{"Value":"29NOV2018"}],
"MessageType":"ExpiryDatesResult"
}
```