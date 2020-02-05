# Tasks

We have created three tasks in order to retrieve data:  _GeoServicesNearRoom_, _fill_extras_ and _retrieving_data_.

* **GeoServicesNearRoom**: Process that fills data of services near the created room (visit https://github.com/cbisio/badi_project_aac/wiki/Services-near-a-room for further information).


* **fill_extras**: Proc that fills the table Extras with data already agreed upon:

* **retrieving_data**: Proc that obtains data from Badi's web page with the gem Httparty. This task is in charge of filling the Rooms, Cities, Users, and Photos models. This task calls the other two. 

# Retrieve data by CLI
These three tasks will run by executing `rake retreive_data[PAGE_NUM, CITY_LETTER]` in our CLI inside our project folder. If a city letter is specified must be 'B', 'V' or 'M and otherwise, it will be 'B' by default. Behind the scenes, this terminal command will automatically call the GeoServicesNearRoom (GeoServicesNearRoom.call(@room.id)) and fill_extras (rake fill_extras). Once this command is executed we'll have our filled database and hence we'll be able to call our endpoints and get responses with real data!

