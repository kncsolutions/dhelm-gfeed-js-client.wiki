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
The call back function to get the response. In the example it is _**show_instruments(response)**_.

## Get Products
### getProducts(param,callback)
To get the products for an exchange(e.g NIFTY) use the _**getProducts(param,callback)**_ function.<br/>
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
alue":"INDIAVIX"},{"Value":"ACC"},{"Value":"ADANIENT"},{"Value":"ADANIPORTS"},{"
Value":"ADANIPOWER"},{"Value":"AJANTPHARM"},{"Value":"ALBK"},{"Value":"AMARAJABA
T"},{"Value":"AMBUJACEM"},{"Value":"ANDHRABANK"},{"Value":"APOLLOHOSP"},{"Value"
:"APOLLOTYRE"},{"Value":"ARVIND"},{"Value":"ASHOKLEY"},{"Value":"ASIANPAINT"},{"
Value":"AUROPHARMA"},{"Value":"AXISBANK"},{"Value":"BAJAJ-AUTO"},{"Value":"BAJAJ
FINSV"},{"Value":"BAJFINANCE"},{"Value":"BALKRISIND"},{"Value":"BALRAMCHIN"},{"V
alue":"BANKBARODA"},{"Value":"BANKINDIA"},{"Value":"BATAINDIA"},{"Value":"BEL"},
{"Value":"BEML"},{"Value":"BERGEPAINT"},{"Value":"BHARATFIN"},{"Value":"BHARATFO
RG"},{"Value":"BHARTIARTL"},{"Value":"BHEL"},{"Value":"BIOCON"},{"Value":"BOSCHL
TD"},{"Value":"BPCL"},{"Value":"BRITANNIA"},{"Value":"CADILAHC"},{"Value":"CANBK
"},{"Value":"CANFINHOME"},{"Value":"CAPF"},{"Value":"CASTROLIND"},{"Value":"CEAT
LTD"},{"Value":"CENTURYTEX"},{"Value":"CESC"},{"Value":"CGPOWER"},{"Value":"CHEN
NPETRO"},{"Value":"CHOLAFIN"},{"Value":"CIPLA"},{"Value":"COALINDIA"},{"Value":"
COLPAL"},{"Value":"CONCOR"},{"Value":"CUMMINSIND"},{"Value":"DABUR"},{"Value":"D
ALMIABHA"},{"Value":"DCBBANK"},{"Value":"DHFL"},{"Value":"DISHTV"},{"Value":"DIV
ISLAB"},{"Value":"DLF"},{"Value":"DRREDDY"},{"Value":"EICHERMOT"},{"Value":"ENGI
NERSIN"},{"Value":"EQUITAS"},{"Value":"ESCORTS"},{"Value":"EXIDEIND"},{"Value":"
FEDERALBNK"},{"Value":"GAIL"},{"Value":"GLENMARK"},{"Value":"GMRINFRA"},{"Value"
:"GODFRYPHLP"},{"Value":"GODREJCP"},{"Value":"GODREJIND"},{"Value":"GRANULES"},{
"Value":"GRASIM"},{"Value":"GSFC"},{"Value":"HAVELLS"},{"Value":"HCC"},{"Value":
"HCLTECH"},{"Value":"HDFCBANK"},{"Value":"HDFC"},{"Value":"HEROMOTOCO"},{"Value"
:"HEXAWARE"},{"Value":"HINDALCO"},{"Value":"HINDPETRO"},{"Value":"HINDUNILVR"},{
"Value":"HINDZINC"},{"Value":"IBULHSGFIN"},{"Value":"ICICIBANK"},{"Value":"ICICI
PRULI"},{"Value":"IDBI"},{"Value":"IDEA"},{"Value":"IDFCBANK"},{"Value":"IDFC"},
{"Value":"IFCI"},{"Value":"IGL"},{"Value":"INDIACEM"},{"Value":"INDIANB"},{"Valu
e":"INDIGO"},{"Value":"INDUSINDBK"},{"Value":"INFIBEAM"},{"Value":"INFRATEL"},{"
Value":"INFY"},{"Value":"IOC"},{"Value":"IRB"},{"Value":"ITC"},{"Value":"JETAIRW
AYS"},{"Value":"JINDALSTEL"},{"Value":"JISLJALEQS"},{"Value":"JPASSOCIAT"},{"Val
ue":"JSWSTEEL"},{"Value":"JUBLFOOD"},{"Value":"JUSTDIAL"},{"Value":"KAJARIACER"}
,{"Value":"KOTAKBANK"},{"Value":"KPIT"},{"Value":"KSCL"},{"Value":"KTKBANK"},{"V
alue":"L&TFH"},{"Value":"LICHSGFIN"},{"Value":"LT"},{"Value":"LUPIN"},{"Value":"
M&MFIN"},{"Value":"M&M"},{"Value":"MANAPPURAM"},{"Value":"MARICO"},{"Value":"MAR
UTI"},{"Value":"MCDOWELL-N"},{"Value":"MCX"},{"Value":"MFSL"},{"Value":"MGL"},{"
Value":"MINDTREE"},{"Value":"MOTHERSUMI"},{"Value":"MRF"},{"Value":"MRPL"},{"Val
ue":"MUTHOOTFIN"},{"Value":"NATIONALUM"},{"Value":"NBCC"},{"Value":"NCC"},{"Valu
e":"NESTLEIND"},{"Value":"NHPC"},{"Value":"NIITTECH"},{"Value":"NMDC"},{"Value":
"NTPC"},{"Value":"OFSS"},{"Value":"OIL"},{"Value":"ONGC"},{"Value":"ORIENTBANK"}
,{"Value":"PAGEIND"},{"Value":"PCJEWELLER"},{"Value":"PEL"},{"Value":"PETRONET"}
,{"Value":"PFC"},{"Value":"PIDILITIND"},{"Value":"PNB"},{"Value":"POWERGRID"},{"
Value":"PTC"},{"Value":"PVR"},{"Value":"RAMCOCEM"},{"Value":"RAYMOND"},{"Value":
"RBLBANK"},{"Value":"RCOM"},{"Value":"RECLTD"},{"Value":"RELCAPITAL"},{"Value":"
RELIANCE"},{"Value":"RELINFRA"},{"Value":"REPCOHOME"},{"Value":"RPOWER"},{"Value
":"SAIL"},{"Value":"SBIN"},{"Value":"SHREECEM"},{"Value":"SIEMENS"},{"Value":"SO
UTHBANK"},{"Value":"SREINFRA"},{"Value":"SRF"},{"Value":"SRTRANSFIN"},{"Value":"
STAR"},{"Value":"SUNPHARMA"},{"Value":"SUNTV"},{"Value":"SUZLON"},{"Value":"SYND
IBANK"},{"Value":"TATACHEM"},{"Value":"TATACOMM"},{"Value":"TATAELXSI"},{"Value"
:"TATAGLOBAL"},{"Value":"TATAMOTORS"},{"Value":"TATAMTRDVR"},{"Value":"TATAPOWER
"},{"Value":"TATASTEEL"},{"Value":"TCS"},{"Value":"TECHM"},{"Value":"TITAN"},{"V
alue":"TORNTPHARM"},{"Value":"TORNTPOWER"},{"Value":"TV18BRDCST"},{"Value":"TVSM
OTOR"},{"Value":"UBL"},{"Value":"UJJIVAN"},{"Value":"ULTRACEMCO"},{"Value":"UNIO
NBANK"},{"Value":"UPL"},{"Value":"VEDL"},{"Value":"VGUARD"},{"Value":"VOLTAS"},{
"Value":"WIPRO"},{"Value":"WOCKPHARMA"},{"Value":"YESBANK"},{"Value":"ZEEL"}],
"M
essageType":"ProductsResult"}
```