# Purpose

This document pretends to show why and how grape is implemented in this project. Furthermore, it also describes a common design pattern when integrating it with our API Rest. 

# Why are we using it?

* Badi expects us to use it since they use it in his backend side (although it doesn't seem an argumented reason it is something to take into account).
* Grape within Rails makes it easy to standardize the syntax of your API.
* Taking into account the reason above, it will help to have a more cohesive and readable code and structure. Using it, the team will be "oblied to" use the same design pattern.
* Given its defined development API design, it would also lead to a faster development once the team has internalized the framework's core concepts.

# Gems description

* 'grape':
* 'grape-entity':
* 'grape_on_rails_routes':

# How are we implementing it?

Most code that comes from using Grape modules and classes can be found inside app/api/badi folder. The 'api.rb' file is the root class. It mounts Badi::Health to check if the API is alive. In order to allow multiple API versions, it will also mount them, such as Badi::V1::Base. 

Each version will have a base class file that will mount the different classes for that version. Using this approach each version will automatically mount its own classes and hence its own behavior. Moreover, in order to have a coherence between namespacing and folder structure, each version will have its own folder. Inside it, we'll define the base.rb file which will mount all the different classes (rooms, users etc.) that will also be defined inside this folder (rooms.rb, users.rb etc,). Another interesting thing regarding to versioning is adding '/version_tag/' path inside the url. In order not to repeat this pattern inside every class (i.e: get '/v1/rooms', get '/v1/users') we add `version 'version_tag', using: :path` inside the version base class. For instance, we would have the following version 1 base class in our project:

`module Badi
  module V1
    class Base < Grape::API
      version 'V1', using: :path
      mount Badi::V1::Rooms
    end
  end
end`

This means that all the routes inside Rooms class will have the prefix 'V1' without having to specify it directly in that class/routes. 

# Routes

# Entities

# Error handling