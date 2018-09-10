## getLimitation(callback)
To know the information about which functions are enabled according to your subscription call the function _**getLimitation(callback)**_.<br/>
_**Example:**_<br/>

```javascript
var wsclient = new DhelmGfeed({
	api_key: "<apikey>",
	ws_url: "<wsurl>"
});
wsclient.connect(onconnected);
function onconnected(isauthenticated){
  if(isauthenticated==true){
  wsclient.getLimitation(show_limitation);
  }
}
//
function show_limitation(response){
  console.log("\n\n*****LIMITATIONS*****\n\n");
  console.log(response);
}
```
## Sample Response
```json
{"GeneralParams":{"AllowedBandwidthPerHour":-1.0,"AllowedCallsPerHour":7200,"All
owedCallsPerMonth":5356800,"AllowedBandwidthPerMonth":-1.0,"ExpirationDate":1538
159399,"Enabled":true},"AllowedExchanges":[{"AllowedInstruments":200,"DataDelay"
:0,"ExchangeName":"CDS"},{"AllowedInstruments":200,"DataDelay":0,"ExchangeName":
"MCX"},{"AllowedInstruments":200,"DataDelay":0,"ExchangeName":"NFO"},{"AllowedIn
struments":160,"DataDelay":0,"ExchangeName":"NSE"},{"AllowedInstruments":40,"Dat
aDelay":0,"ExchangeName":"NSE_IDX"}],"AllowedFunctions":[{"FunctionName":"GetExc
hangeMessages","IsEnabled":false},{"FunctionName":"GetHistory","IsEnabled":true}
,{"FunctionName":"GetLastQuote","IsEnabled":false},{"FunctionName":"GetLastQuote
Array","IsEnabled":false},{"FunctionName":"GetLastQuoteArrayShort","IsEnabled":f
alse},{"FunctionName":"GetLastQuoteShort","IsEnabled":false},{"FunctionName":"Ge
tMarketMessages","IsEnabled":false},{"FunctionName":"GetSnapshot","IsEnabled":tr
ue},{"FunctionName":"SubscribeRealtime","IsEnabled":false},{"FunctionName":"Subs
cribeSnapshot","IsEnabled":false}],"HistoryLimitation":{"TickEnabled":true,"DayE
nabled":true,"WeekEnabled":true,"MonthEnabled":true,"MaxEOD":100000,"MaxIntraday
":44,"Hour_1Enabled":true,"Hour_2Enabled":true,"Hour_3Enabled":true,"Hour_4Enabl
ed":true,"Hour_6Enabled":true,"Hour_8Enabled":true,"Hour_12Enabled":true,"Minute
_1Enabled":true,"Minute_2Enabled":true,"Minute_3Enabled":true,"Minute_4Enabled":
true,"Minute_5Enabled":true,"Minute_6Enabled":true,"Minute_10Enabled":true,"Minu
te_12Enabled":true,"Minute_15Enabled":true,"Minute_20Enabled":true,"Minute_30Ena
bled":true,"MaxTicks":2},"MessageType":"LimitationResult"}
```
## Parameter details
### callback
The call back function to get the response. In the example it is _**show_instruments(response)**_.<br/>