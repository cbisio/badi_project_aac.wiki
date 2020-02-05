The current approach for the model structure can be found in the image below. It includes the defined models with their fields and associations among them.

![models list](https://github.com/cbisio/badi_project_aac/blob/dev/doc/Models_BADI.png?raw=true)

**Cities:**

Contains the name of the city of each room. We decided to extract it to another table in order to achieve future scalability

**Extras:**

Contains the name of the possible extras. We decided to extract it to another table in order to achieve future scalability

**Extras_rooms:**

In charge of the relationship between the possible extras and the rooms

**Photos:**

Storage of the photos of each room. It also contains the order in which the photos would be shown in the room description

**Room_location_services:**

Additional information of services near each room

_For any further information consult [its own page in our Wiki](https://github.com/cbisio/badi_project_aac/wiki/Services-near-a-room)_

**Room_views:**

Stores the IP that visits a specific room.

**Rooms:**

Information about a specific room.

**Users:**

Information about a specific user. Nowadays, the only users we have in our database are the owners of the rooms, but we decided to create a class "User" instead of "Owner" taking into account future scalability


_All the information is loaded in the database through tasks (excepts the visits of a room). For any further information consult [its own page in our Wiki](https://github.com/cbisio/badi_project_aac/wiki/Retrieving-data)_

