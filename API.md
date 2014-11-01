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
* **updated_at** - The last time this value was updated (in Pacific Standard Time)

## Forecast Current
`http://isitfoggyinsanfrancisco.come/forecast/current` - This endpoint provides identical output to `/forecast` but it limits the results to the current hour.

## JSONP

Of course an API like this is only useful if you can use it. Both of the above endpoints also work with JSONP. To use JSONP, all you need to do is add your callback name as a query string parameter called ```callback``` like so:
```
http://isitfoggyinsanfrancisco.com/forecast?callback=<CALLBACKNAME>
```
or for the current forecast:
```
http://isitfoggyinsanfrancisco.com/forecast/current?callback=<CALLBACKNAME>
```

## Thanks

Isthecityfoggy uses the [Colorscore](https://github.com/quadule/colorscore) and [RMagick](https://github.com/rmagick/rmagick) gems. In fact, they do most of the hard work.

Also, if you do end up using this API please let me know! I originally made it for a portion of my personal site ([sean.neden.name](http://sean.neden.name)) so I would love to know about any other uses for it.
  