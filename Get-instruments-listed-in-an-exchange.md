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
      exchange: "NSE"
    },show_instruments);
  }
}
//
function show_instruments(response){
  console.log("\n\n*****LIST OF INSTRUMENTS ON SEARCH*****\n\n");
   console.log(response);
}
```