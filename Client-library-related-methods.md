Sometimes it be required to tune the client library as per the requirements of your app. For this you can use the following methods to override the default settings.
### setAutoReconnectStatus(isTrue)
Use this method to set auto re connection status. By default the client will automatically try to reconnect.
If you want to disable auto re connection pass _**false **_ as argument. To enable it once again pass _**true**_ as argument.

### setSynchronizationDelay(value)
A delay is required in between making a request and getting the response. The default value is _**1000 mili seconds**_. To override  the default delay call the _**setSynchronizationDelay**_ function with your required delay as parameter.

### setFunctionReleaseTime(value)
When you call a function there is a lock in period. Before that time you cannot call the same function once again. The default lock in time is _**100 ms**_. With the _**setFunctionReleaseTime**_ function you can override that lock in time.

### setMultiplier(value)
For certain functions response time will be higher than usual. To receive the response successfully, the delay between request and response is multiplied by a factor. The default value is _**30**_. To set a multiplication factor of your choice use the _**setMultiplier**_ function.

**[NB : To get the best result, play with the client library and tune the values as per your requirements.]**