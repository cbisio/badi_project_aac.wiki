# Purpose

The idea is to add more power to the search and order filter, adding more variables to each room depending his geolocation and services near this location.

In V1 the diferent categories are:

| Category| Includes | 
| ------------- | ------------- |
| Health | Doctors, hospital and pharmacies near the location. |
| Leisure | NightLife, cinema and sport. |
| Transport | Bus, subway and train. |
| Food | Restaurant and Supermarket. |
| Tourism | Points of interest for tourists. |

# How to use it?

Each time a room is created, this service object will be called for calculate the values for each category and save it associated to the room.

The service object will find for each category how many of them there are near the room location. SO uses TomTom Api.

```ruby
 GeoServicesNearRoom.call(room_id)
```

| Param | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- | 
| room_id | Integer | Yes | Room Id of the room where categories will be calculated|


# Links

## API: 
* Points of Interest Search: https://developer.tomtom.com/content/search-api-explorer/

`​/search​/{versionNumber}​/poiSearch​/{query}.{ext}`

## Categories:
* There are a lot of diferent POI in TomTom's API. In nexts versions will be a great idea to add more acurated categories. 

`https://developer.tomtom.com/content/search-api-explorer#/POI%20Categories/get_search__versionNumber__poiCategories__ext_`

# Cron Task
Every day a CRON task will be executed. This task will update room_location_services for rooms that hasn't been updated in last 30 days.

## Task
`update_room_location_services.rake`

```ruby
namespace :rls do 
  desc 'update room location services'
  task update_rls: :environment do
    RoomLocationService.where('updated_at < ?',Date.today-30).each{|x| GeoServicesNearRoom.call(x.id)}
  end
end
```


To execute: 
`rake rls:update_rls`


## Cron using **whenever** gem
`gemfile`

```ruby
gem 'whenever', require: false
```

`config/schedule.rb`

```ruby
set :output, "/log/cron_log.log"
every 1.day, at: '4:00 am' do
  rake 'rls:update_rls'
end
```

- We set cron task with  (doesn't works on windows)

`wheneverize .`

`whenever --load-file config/schedule.rb`

> Info: http://blog.desafiolatam.com/tareas-cron-en-ruby-on-rails/