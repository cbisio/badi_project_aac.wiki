After a complete study of the market, we decided that the three best options were 
* [Google Maps API](https://cloud.google.com/maps-platform/?hl=es)
* [Tomtom API](https://developer.tomtom.com/)
* [Mapbox](https://www.mapbox.com/)

As Google Maps API is not free, it was the first option to be discarded.

We tried Tomtom and Mapbox, and both provided us with a very similar service. 
At first, we decided to use Mapbox because it has better documentation than Tomtom's one. However, Mapbox was not providing geo bounds for addresses with hierarchies less than a city type (for instance, streets). Consequently, given that TomTom always provides a top-left point and a bottom-right point (geo bounds) for any type of location, we finally decided to use it as our geocoding service provider.

```
{
    "summary": {
        "query": "barcelona",
        "queryType": "NON_NEAR",
        "queryTime": 61,
        "numResults": 2,
        "offset": 0,
        "totalResults": 5425,
        "fuzzyLevel": 1
    },
    "results": [
        {
            "type": "Geography",
            "id": "ES/GEO/p0/51742",
            "score": 2.5224599838256836,
            "entityType": "Municipality",
            "address": {
                "municipality": "Barcelona",
                "countrySecondarySubdivision": "Barcelona",
                "countrySubdivision": "Cataluña",
                "countryCode": "ES",
                "country": "España",
                "countryCodeISO3": "ESP",
                "freeformAddress": "Barcelona"
            },
            "position": {
                "lat": 41.38792,
                "lon": 2.16992
            },
            "viewport": {
                "topLeftPoint": {
                    "lat": 41.46827,
                    "lon": 2.05248,
                    "valid": true
                },
                "btmRightPoint": {
                    "lat": 41.31704,
                    "lon": 2.22998,
                    "valid": true
                }
            },
            "boundingBox": {
                "topLeftPoint": {
                    "lat": 41.46827,
                    "lon": 2.05248
                },
                "btmRightPoint": {
                    "lat": 41.31704,
                    "lon": 2.22998
                }
            },
            "dataSources": {
                "geometry": {
                    "id": "00005858-5800-1200-0000-00007d2c9e32"
                }
            }
        },
        {
            "type": "Geography",
            "id": "PH/GEO/p0/11117",
            "score": 2.3824400901794434,
            "entityType": "Municipality",
            "address": {
                "municipality": "Barcelona",
                "countrySecondarySubdivision": "Sorsogon",
                "countrySubdivision": "Bicol Region",
                "countryCode": "PH",
                "country": "Philippines",
                "countryCodeISO3": "PHL",
                "freeformAddress": "Barcelona, Bicol Region"
            },
            "position": {
                "lat": 12.86747,
                "lon": 124.14374
            },
            "viewport": {
                "topLeftPoint": {
                    "lat": 12.87716,
                    "lon": 124.07156,
                    "valid": true
                },
                "btmRightPoint": {
                    "lat": 12.79582,
                    "lon": 124.15566,
                    "valid": true
                }
            },
            "boundingBox": {
                "topLeftPoint": {
                    "lat": 12.87716,
                    "lon": 124.07156
                },
                "btmRightPoint": {
                    "lat": 12.79582,
                    "lon": 124.15566
                }
            },
            "dataSources": {
                "geometry": {
                    "id": "00005858-5800-1200-0000-000077371225"
                }
            }
        }
    ]
}
```
_Example of output from TomTom for a search of "Barcelona" limiting the result to two._