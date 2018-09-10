Sometimes it be required to tune the client library as per the requirements of your app. For this you can use the following methods to override the default settings.
### setAutoReconnectStatus(isTrue)
Use this method to set auto re connection status. By default the client will automatically try to reconnect.
If you want to disable auto re connection pass _**false **_ as argument. To enable it once again pass _**true**_ as argument.

### setSynchronizationDelay(value)
A delay is required in between making a request and getting the response. The default value is _**1000**_. To override  the default delay call the _``**setSynchronizationDelay**``_ function with your required delay as parameter.