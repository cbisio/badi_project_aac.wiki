# Purpose

This document pretends to show why and how grape is implemented in this project. Furthermore, it also describes a common design pattern when integrating it with our API Rest. If any more information is needed, visit https://github.com/ruby-grape/grape#basic-usage.

# Why are we using it?

* Badi expects us to use it since they use it in his backend side (although it doesn't seem an argumented reason it is something to take into account).
* Grape within Rails makes it easy to standardize the syntax of your API.
* Taking into account the reason above, it will help to have a more cohesive and readable code and structure. Using it, the team will be "oblied to" use the same design pattern.
* Given its defined development API design, it would also lead to a faster development once the team has internalized the framework's core concepts.

# Gems description

* 'grape': REST-like API framework for Ruby.
* 'grape-entity': Allows defining which fields of the defined rails models are going to be included in the response object.
* 'grape_on_rails_routes': View Rails-like routes for the Grape API's mounted on Rails.

# How are we implementing it?

Most code that comes from using Grape modules and classes can be found inside app/api/badi folder. The 'api.rb' file is the root class. It mounts Badi::Health to check if the API is alive. In order to allow multiple API versions, it will also mount them, such as Badi::V1::Base. 

Each version will have a base class file that will mount the different classes for that version. Using this approach each version will automatically mount its own classes and hence its own behavior. Moreover, in order to have a coherence between namespacing and folder structure, each version will have its own folder. Inside it, we'll define the base.rb file which will mount all the different classes (rooms, users etc.) that will also be defined inside this folder (rooms.rb, users.rb etc,). Another interesting thing regarding to versioning is adding '/version_tag/' path inside the url. In order not to repeat this pattern inside every class (i.e: get '/v1/rooms', get '/v1/users') we add `version 'version_tag', using: :path` inside the version base class. For instance, we would have the following version 1 base class in our project:

```ruby
module Badi
  module V1
    class Base < Grape::API
      version 'V1', using: :path
      mount Badi::V1::Rooms
    end
  end
end
```

This means that all the routes inside Rooms class will have the prefix 'V1' without having to specify it directly in that class/routes. To make the example above clearer, the Rooms class (located in .../V1/rooms.rb) that is being mounted like `mount Badi::V1:Rooms` could look like this:

```ruby
module Badi
  module V1
    class Rooms < Grape::API
      desc 'Returns a status ok'
      get '/' do
        status :ok
      end
    end
  end
end
```

# Routes and JSON response

To visualize the routes in our terminal we're using the 'grape_on_rails_routes' gem. To do it, just run `rails grape:routes` in the command line interface (being inside our project directory). Routes are defined inside the class that inherits from Grape::API. For instance, the health endpoint can be used as an example to show how we create a root and its response:

```ruby
module Badi
  class Health < Grape::API
    desc 'Returns the health of the service'
    get '/health' do
      status :ok
    end
  end
end
```

Furthermore, notice the 'desc' command to give a description of what is indeed doing the specified route. We must use it to have a more readable and cleaner code.

# Entities

Entities are useful to define which fields of a specific model are going to be sent to the frontend side. We use this approach by using the 'grape-entity' gem. Given that each version can have different entities' behavior, we define an entities folder inside every version folder. Inside it, we define the different class entities that we want to use in our current application version. For example, we could define the room entity class in V1/entities/room.rb like so:

```ruby
module Badi
  module V1
    module Entities
      class Room < Grape::Entity
        expose :name
        expose :adress
        expose :photos
      end
    end
  end
end
```

Afterward, when sending a JSON from a specific route, we would do it like in the simple example below (using the 'present' instruction):

```ruby
module Badi
  module V1
    class Room < Grape::API
      desc 'Returns a room'
      get 'rooms/:id' do
        room = Room.find(params[:id])
        present room, with: Badi::V1::Entities::Room
      end
    end
  end
end
```

With this instruction, we would only send the name, address and photos room fields whenever get 'V1/rooms/room_id' is executed. For any other doubts, we can visit https://github.com/ruby-grape/grape-entity.

# Error handling

In order to preserve the versioning approach, each version will have a specific exception handler. The file containing it is placed inside the version folder and named `exception_handler.rb`. For version one, it could look like in the code below. 

```ruby
module Badi
  module V1
    module ExceptionHandler
      extend ActiveSupport::Concern

      class RoomNotFound < StandardError; end

      included do
        rescue_from Badi::V1::ExceptionHandler::RoomNotFound do |e|
          error!(e.message, 404)
        end

        rescue_from ActiveRecord::RecordInvalid do |e|
            error!(e.message, 422)
        end
      end
    end
  end
end
```
Extending `ActiveSupport::Concern` allows us to use the included function, which we'll use to rescue raised errors and send them as a response. Notice that we can either rescue custom error classes like `RoomNotFound` as well as the ones provided, for example, by `ActiveRecord::RecordInvalid`. Moreover, we take advantage of the grape `error!` function to send a JSON error response. As can be seen in the code above, it accepts two parameters: error message and status code. In order to provide exception handler to the whole version, it must be included in the 'base.rb' file like shown below:

```ruby
module Badi
  module V1
    class Base < Grape::API
      version 'V1', using: :path
      include Badi::V1::ExceptionHandler
    end
  end
end
```
Once exception handlers are defined, we need to know how to raise custom errors. To do it, we use the raise() function. For instance, if we want to use the `RoomNotFound` custom error that we previously defined, we would do it like this `raise Badi::V1::ExceptionHandler::RoomNotFound, 'This room could not be found.'`. Notice that the second parameter corresponds to the error message that will later be handled in the exception handler using 'e.message'.