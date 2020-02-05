For retrieving data we have created three tasks:  _GeoServicesNearRoom_, _fill_extras_ and _retrieving_data_

**GeoServicesNearRoom**: Process that fills data of services near the created room.

CALL: _GeoServicesNearRoom.call(@room.id)_


**fill_extras**: Proc that fills the table Extras with data already agreed upon:

CALL: _rake fill_extras_


**retrieving_data**: Proc that obtains data from Badi web page with the gem httparty. This task is in charge of filling the models Rooms, Cities, Users and Photos. This tasks calls the other two. 

CALL: _rake retrieve_data[PAGE_NUM, CITY_LETTER]_ 

