# Basic Flow:

1) In iOs App we have a search box. 
When we write 3 or more characters we will get a list of suggested locations. Every time a new character is written the suggested list will be refreshed with new data.

2) When we select a location, we will get a new list with rooms that are inside the bounds (and the name of the city if we select a city or a street of a city, not if we select a country) of the selected location.
 
3) When we select a room from the previous list, we will get the room details.

# Endpoints and Request parameters

| The following table describes the parameters that can be used in a Request.| 
| ------------- | 
| Required parameters must be used or the call will fail. | 
| Optional parameters, which are highlighted with [square brackets], may be used.| 
| If there is a default value that will be assumed when an optional parameter is not used, it is shown in the table. The order of request parameters is not important.|

## Search locations
* `http://3.82.105.143:3000/V1/search    -> returns locations list (JSON)` 

|Param|Type|Required| Description |
| ------------- | ------------- | ------------- | ------------- | 
| text | String| Yes| String to search |


## Search rooms
* `http://3.82.105.143:3000/V1/rooms -> returns room list (JSON)`

|Param|Type|Required| Description |
| ------------- | ------------- | ------------- | ------------- | 
| city | String| No| Name of the city where find the rooms |
| topleft_lat | Double | Yes| Coordinates of top left Latitude point (geomapping - x0)  |
| btmright_lat | Double | Yes| Coordinates of bottom right Latitude point (geomapping - x1 ) |
| topleft_long | Double | Yes| Coordinates of top left longitude point (geomapping - y0) |
| btmright_long | Double | Yes| Coordinates of bottom right longitude point (geomapping - y1) |
| page | Integer | No| Page number if pagination is desired (it must be passed along with the size param) |
| size| Integer | No| Size of a page number if pagination desired (it must be passed along with the page param) |
 
## Room detail
* `http://3.82.105.143:3000/V1/room/ -> returns room details (JSON)`

|Param|Type|Required| Description |
| ------------- | ------------- | ------------- | ------------- | 
| id | integer | Yes| Room id to search |


