# Basic Flow:

1) In iOs App we have a search box. 
When we write 3 or more characters we will get a list of suggested locations. Every time a new character is written the suggested list will be refreshed with new data.

2) When we select a location, we will get a new list with rooms that are inside the bounds (and the name of the city if we select a city or a street of a city, not if we select a country) of the selected location.
 
3) When we select a room from the previous list, we will get the room details.

# End Points

1) http://ourwebsite.com/V1/search?text=STRING_TO_FIND -> returns locations list (JSON)

2) http://ourwebsite.com/V1/rooms?city=CITY_NAME(or-nil)&topleft_lat=NUMBER&btmright_lat=NUMBER&topleft_long=NUMBER&btmright_long=NUMBER -> returns room list (JSON)

3) http://ourwebsite.com/V1/rooms/ROOM_ID -> returns room details (JSON)
