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
| limit | String| No| Number of locations that will be provided |


Example of returned JSON:

```json
{
  "locations": [
    {
      "name": "Barcelona",
      "city": "Barcelona",
      "topleft_lat": 41.46827,
      "topleft_lon": 2.05248,
      "btmright_lat": 41.31704,
      "btmright_lon": 2.22998
    },
    {
      "name": "Montcada I Reixac (Barcelona)",
      "city": "Montcada I Reixac",
      "topleft_lat": 41.46822,
      "topleft_lon": 2.09217,
      "btmright_lat": 41.36347,
      "btmright_lon": 2.22297
    },
    {
      "name": "L'Hospitalet de Llobregat (Barcelona)",
      "city": "L'Hospitalet de Llobregat",
      "topleft_lat": 41.46822,
      "topleft_lon": 2.09217,
      "btmright_lat": 41.36347,
      "btmright_lon": 2.22297
    },
    {
      "name": "Catalonia",
      "city": null,
      "topleft_lat": 42.32345,
      "topleft_lon": 1.36062,
      "btmright_lat": 41.19273,
      "btmright_lon": 2.77777
    }, 
    {
      "name": "Calle Barcelona, 08480 L'Ametlla del Vallès",
      "city": "L'Ametlla del Vallès",
      "topleft_lat": 41.66215,
      "topleft_lon": 2.26654,
      "btmright_lat": 41.66177,
      "btmright_lon": 2.26667
    },
    {
      "name": "Calle Barcelona, 16410 Horcajo de Santiago",
      "city": "Horcajo de Santiago",
      "topleft_lat": 39.8439,
      "topleft_lon": -3.00112,
      "btmright_lat": 39.84364,
      "btmright_lon": -3.00069
    }
  ]
}
```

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
| sort_by| String | No| Allowed values: 'health', 'leisure', 'transport', 'food' and 'tourism'. Other values will result in an error. By specifying this parameter the results will be sorted from rooms that have more of the specified service to the ones that have it the less. |
 

## Room detail
* `http://3.82.105.143:3000/V1/room/ -> returns room details (JSON)`

|Param|Type|Required| Description |
| ------------- | ------------- | ------------- | ------------- | 
| id | integer | Yes| Room id to search |

Example of returned JSON:

```json
{
  "id": 5,
  "name": "Habitación doble. Baño privado. Cama doble o individual",
  "price": 700,
  "bills_included": false,
  "deposit": 700,
  "room_size": 12,
  "property_size": 108,
  "description": "Room description",
  "latitude": 41.414176841706144,
  "longitude": 2.1457681218977704,
  "num_visits": 11,
  "created_at": "2020-02-03T14:40:49.271Z",
  "updated_at": "2020-02-03T14:58:02.330Z",
  "owner": {
    "id": 5,
    "name": "Rosa María j.",
    "birth_date": "1984-05-20",
    "gender": "Female",
    "about": "Decoradora, tranquila y Europea",
    "created_at": "2020-02-03T14:40:49.183Z",
    "updated_at": "2020-02-03T14:40:49.183Z"
  },
  "address": "Carrer de Sant Eudald, el Coll, Gràcia, Barcelona, Barcelonès, Barcelona, Catalonia, 08023, Spain",
  "city": {
    "id": 6,
    "name": "Barcelona",
    "created_at": "2020-02-03T14:40:49.211Z",
    "updated_at": "2020-02-03T14:40:49.211Z"
  },
  "currency": "€",
  "extras": [
    {
      "id": 9,
      "name": "Smoking allowed",
      "created_at": "2020-02-03T14:38:42.390Z",
      "updated_at": "2020-02-03T14:38:42.390Z"
    },
    {
      "id": 5,
      "name": "Furnished",
      "created_at": "2020-02-03T14:38:42.369Z",
      "updated_at": "2020-02-03T14:38:42.369Z"
    }
  ],
  "photos": [
    {
      "id": 1,
      "url": "https://d1jhx8f0okmpxm.cloudfront.net/uploads/pictures/width_1080_3d7d1e98-c347-4d9a-a304-256321b2f0a3.jpeg",
      "order": 1,
      "created_at": "2020-02-03T14:40:53.633Z",
      "updated_at": "2020-02-03T14:40:53.633Z",
      "room_id": 5
    },
    {
      "id": 2,
      "url": "https://d1jhx8f0okmpxm.cloudfront.net/uploads/pictures/width_1080_e7d3f310-da0a-4208-a795-9d8c855ee299.jpeg",
      "order": 2,
      "created_at": "2020-02-03T14:40:53.642Z",
      "updated_at": "2020-02-03T14:40:53.642Z",
      "room_id": 5
    },
    {
      "id": 3,
      "url": "https://d1jhx8f0okmpxm.cloudfront.net/uploads/pictures/width_1080_9fb44580-254d-4d18-887e-055655a0f8c2.jpeg",
      "order": 3,
      "created_at": "2020-02-03T14:40:53.659Z",
      "updated_at": "2020-02-03T14:40:53.659Z",
      "room_id": 5
    } 
  ],
  "room_location_service": {
    "id": 1,
    "health": 0,
    "leisure": 3,
    "transport": 2,
    "food": 4,
    "tourism": 0,
    "room_id": 5,
    "created_at": "2020-02-03T14:40:53.616Z",
    "updated_at": "2020-02-03T14:40:53.616Z"
  }
}
```
