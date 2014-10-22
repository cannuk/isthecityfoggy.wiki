# Is The City Foggy

The city I am referring to is San Francisco of course. I was shocked to find out that of all the weather API's out there, none could answer the simple question of was our fair city covered in a layer of fog. I did however find out that <a href="http://sfgate.com">SF Gate</a> had an animated image of the forecast for fog over a 24 hour period. So, using a few gems, I was able to pick apart the animated gif of the forecast frame by frame and provide a JSON based api. The API has 2 endpoints, described below:

## Forecast
`http://isitfoggyinsanfrancisco.com/forecast/` The forecast API will provide you with an hour by hour feed of the fog forecast for a 24 hour period. The response is an array of hourly predictions with the following structure:

`
{
"foggy": "yes",
"hour": 0,
"updated_at": "2014-10-20T01:03:25Z"
}
`
### Attributes
* **foggy** - Holds one of three possible values describing whether or not San Francisco is foggy. Yes - The city is foggy. No - The city is foggy. Probably - Not really sure, but the city is probably foggy. 
* **hour** - A value between 0 and 23 indicating the 0 based index of the hour.
8 **updated_at** - The last time this value was updated (in Pacific Standard Time)

## Current Forecast
You can also get the forecast filtered to the current hour via `http://isitfoggyinsanfrancisco.com/forecast/current`. The structure returned will be identical to a single element of the forecast array.

## JSONP

Both of the above endpoints can work with JSONP. Simply pass a callback parameter in the URL, like so:
`http://isitfoggyinsanfrancisco.com/forecast?callback=` or `http://isitfoggyinsanfrancisco.com/forecast/current?callback=`

