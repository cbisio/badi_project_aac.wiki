After a complete study of the market, we decided that the three best options were 
* [Google Maps API](https://cloud.google.com/maps-platform/?hl=es)
* [Tomtom API](https://developer.tomtom.com/)
* [Mapbox](https://www.mapbox.com/)

As Google Maps API is not free, it was the first option to be discarded.

We tried Tomtom and Mapbox, and both provided us with a very similar service. 
At first, we decided to use Mapbox because it has better documentation than Tomtom's one. However, Mapbox was not providing geo bounds for addresses with hierarchies less than a city type (for instance, streets). Consequently, given that TomTom always provides a top-left point and a bottom-right point (geo bounds) for any type of location, we finally decided to use it as our geocoding service provider.

