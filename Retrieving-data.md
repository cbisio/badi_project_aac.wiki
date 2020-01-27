For retrieving data we have created two tasks: **retrieving_data** and **fill_extras**

The first one obtains data from the Badi web page with the gem httparty. This task is in charge of filling the models Rooms, Cities, Users and Photos.
To execute the task:

_rake retrieving_data_namespace:retrieving_data[PAGE_NUM]_

The second one, fills the table Extras with data already agreed upon:

_rake fill_extras_namespace:fill_extras_