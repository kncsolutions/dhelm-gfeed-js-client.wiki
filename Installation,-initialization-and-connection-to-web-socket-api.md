# Installation
npm i dhelmgfeedclient
# Initialize the client:
```javascript
var DhelmGfeed = require("dhelmgfeedclient").DhelmGfeed;
var CONSTANTS = require("dhelmgfeedclient").CONSTANTS;
var wsclient = new DhelmGfeed({
	api_key: "<API KEY>",
	ws_url: "<WEB SOCKET ENDPOINT URL>"
});
```
**"WEB SOCKET ENDPOINT URL"**-You will get on subscription.<br/>
**"API KEY"**-Your api key to connect to the web socket.<br/>
_**Parameters:**_<br/>
**Mandatory parameters:**

| Parameter Name | Type |
|:---:|:---:|
|  **_api_key_**  | String |
|  **_ws_url_**  | String |

**Optional parameters:**

| Parameter Name | Type | Description|
|:---|:---|:---|
|  **_auto_reconnect_**  | boolean |  By default the client will automatically try to reconnect.<br/> If set to _**false**_ , auto re connection attempts will not be made.|
|  **_multiplier_**  | integer |  Multiplier to increase the duration of delay to receive <br/>the responses with longer length. The default value is 30.|
|  **_synchronization_delay_**  | integer |  The delay required to receive response for a request. Default value is 1000.|
|  **_function_release_time_**  | integer |  The systematic delay between subsequent calls to the same function. Default value is 100.|


# Connection
After initialization, next step is to establish the connection. Call the method:
```javascript
wsclient.connect(callback);
```
**Example:**<br/>
```javascript
wsclient.connect(onconnected);
function onconnected(isauthenticated){
//Your staff goes here
}
```
If the connection is successfully established, the callback function will be called with _**"true"**_ as argument.