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