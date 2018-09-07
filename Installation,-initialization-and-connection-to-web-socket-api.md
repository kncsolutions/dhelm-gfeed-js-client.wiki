# Installation
# Initialize the client:
```javascript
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
|  **_auto_reconnect_**  | boolean |  By default the client will automatically try to reconnect.<br/> If set to _**false**_ , auto reconnection attempts will not be made.|
|  **_auto_reconnect_**  | boolean |  By default the client will automatically try to reconnect.<br/> If set to _**false**_ , auto reconnection attempts will not be made.|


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