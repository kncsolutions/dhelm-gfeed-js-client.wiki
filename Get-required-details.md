To extract  data in filtered way, certain details are necessary. E.g. to extract the listed instruments for an exchange in a filtered way, you have to pass certain [optional parameters](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-instruments-listed-in-an-exchange#parameter-details).<br/>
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
{"Request":{"Exchange":"NFO","MessageType":"GetInstrumentTypes"},
"Result":[{"Value":"FUTIDX"},{"Value":"FUTIVX"},{"Value":"FUTSTK"},{"Value":"OPTIDX"},{"Value":
"OPTSTK"}],
"MessageType":"InstrumentTypesResult"}
```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|
### callback
The call back function to get the response. In the example it is _**show_instruments(response)**_.<br/>
[[Go to Top]](#table-of-contents)
## Get Products
### getProducts(param,callback)
To get the products for an exchange(e.g NIFTY) use the _**getProducts(param,callback)**_ function.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getProducts({
      exchange: "NFO",
    },show_products);
   
  }
}
//example callback function for getProduct
function show_products(response){
  console.log("\n\n*****PRODUCTS*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NFO","MessageType":"GetProducts"},"Result":[{"Value":"BA
NKNIFTY"},{"Value":"FTSE100"},{"Value":"NIFTYCPSE"},{"Value":"NIFTYINFRA"},{"Val
ue":"NIFTYIT"},{"Value":"NIFTYMID50"},{"Value":"NIFTYPSE"},{"Value":"NIFTY"},{"V
alue":"INDIAVIX"},{"Value":"ACC"},
................................
],
"MessageType":"ProductsResult"}
```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**instrument_type**_|String|E.g FUTIDX, OPTIDX|
### callback
The call back function to get the response. In the example it is _**show_products(response)**_.<br/>
[[Go to Top]](#table-of-contents)
## Get Expiry Dates
getExpiryDates(param,callback)
To get the expiry dates for different products of an exchange use the _**getExpiryDates(param,callback)**_ function.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
    wsclient.getExpiryDates({
      exchange: "NFO",
      instrument_type:"FUTIDX",
      product: "BANKNIFTY"
    },show_expirydates);
   
  }
}
//example callback function for getProduct
function show_expirydates(response){
  console.log("\n\n*****EXPIRY DATES*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NFO","InstrumentType":"FUTIDX","Product":"BANKNIFTY","Me
ssageType":"GetExpiryDates"},"Result":[{"Value":"25OCT2018"},{"Value":"27SEP2018
"},{"Value":"29NOV2018"}],"MessageType":"ExpiryDatesResult"}
```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**instrument_type**_|String|E.g FUTIDX, OPTIDX|
|_**product**_|String|The product, e.g. NIFTY,BANKNIFTY etc|
### callback
The call back function to get the response. In the example it is _**show_expirydates(response)**_.<br/>
[[Go to Top]](#table-of-contents)
## Get Option Types
### getOptionTypes(param,callback)
To get the option types available use the _**getOptionTypes(param,callback)**_function.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
     wsclient.getOptionTypes({
      exchange: "NFO",
      instrument_type:"FUTIDX",
      product: "BANKNIFTY",
      expiry:"25OCT2018"
    },show_option_types);
   
  }
}
//example callback function for getProduct
function show_option_types(response){
  console.log("\n\n*****OPTION TYPES*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NFO","InstrumentType":"FUTIDX","Product":"BANKNIFTY","Ex
piry":"25OCT2018","MessageType":"GetOptionTypes"},"Result":[{"Value":"FF"},{"Val
ue":"XX"}],"MessageType":"OptionTypesResult"}
```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**instrument_type**_|String|E.g FUTIDX, OPTIDX|
|_**product**_|String|The product, e.g. NIFTY,BANKNIFTY etc|
|_**expiry**_|String|The expiry date, e.g. 25OCT2018|
### callback
The call back function to get the response. In the example it is _**show_option_types(response)**_.<br/>
[[Go to Top]](#table-of-contents)
## Get Strike Prices
### getStrikePrices(param,callback)
To get all the strike prices use the getStrikePrices(param,callback) _**function**_.<br/>
_**Example:**_<br/>
```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
     wwsclient.getStrikePrices({
      exchange: "NFO"
    },show_strike_prices);
   
  }
}
//
function show_strike_prices(response){
  console.log("\n\n*****LIST OF STRIKE PRICES*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"Request":{"Exchange":"NFO","MessageType":"GetStrikePrices"},"Result":[{"Value"
:"0"},{"Value":"25800"},{"Value":"25900"},{"Value":"26000"},{"Value":"26100"},{"
Value":"26200"},{"Value":"26300"},{"Value":"26400"},{"Value":"26500"},
............................
],
"MessageType":"StrikePricesResult"}

```
## Parameter details
**Mandatory parameters:**

| Parameter Name | Type |Description|
|:---|:---|:---|
|  **_exchange_**  | String |The name of the exchange. The valid names can be found by calling the<br/> [getExchanges](https://github.com/kncsolutions/dhelm-gfeed-js-client/wiki/Get-Subscribed-Exchanges) function|

**Optional fields:**<br/>

| Parameter Name | Type |Description|
|:---|:---|:---|
|_**instrument_type**_|String|E.g FUTIDX, OPTIDX|
|_**product**_|String|The product, e.g. NIFTY,BANKNIFTY etc|
|_**expiry**_|String|The expiry date, e.g. 25OCT2018|
|_**optiontype**_|String|The option type, e.g. PE,CE etc|
### callback
The call back function to get the response. In the example it is _**show_strike_prices(response)**_.<br/>
[[Go to Top]](#table-of-contents)