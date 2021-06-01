# Backend Routes

## Friends

* A logged in user may add or remove friends.

  * `POST /api/friend/user_id`
  * `DELETE /api/friend/user_id`

## Message

* A logged in user may add, edit, or delete a message.
  
  * `POST /api/messages/user_id`
  * `PUT /api/messages/message_id`
  * `DELETE /api/messages/message_id`

## Search

* A logged in user can search through users or friends on the site 

  * `POST /api/search/`
  * `POST /api/search/friends`

## Game

* Logged in users will have their stats tracked on the site

  * `POST /api/game/wins`
  * `POST /api/search/losses`
  * `POST /api/search/ties`
  * `POST /api/search/times_played`

* Bonus: Users will have moves tracked for smarter computer moves

  * `POST /api/game_patterns`

# Database Schema
![Schema](https://github.com/brentarimoto/Log-On/blob/main/wiki/Schema/Log-On%20Database%20Schema.png)

