# Backend Routes

## User

* A logged in user can edit parts of their account.

  * `PUT /api/AUTH/user_id`

## Friends

* A logged in user may add or remove friends.

  * `GET /api/friends/`
  * `POST /api/friends/user_id`
  * `PUT /api/friends/user_id`
  * `DELETE /api/friends/friend_id`

## Message

* A logged in user may add, edit, or delete a message.
  
  * `GET /api/messages/`
  * `POST /api/messages/friend_id`
  * `DELETE /api/messages/message_id`

## Search

* A logged in user can search through users or friends on the site 

  * `GET /api/search/`
  * `GET /api/search/user_id`

## Game

* Users can get game information. (Game stats are updated through sockets.)

  * `GET /api/games`

* Bonus: Users will have moves tracked for smarter computer moves

  * `POST /api/game_patterns`

# Database Schema
![Schema](https://github.com/brentarimoto/Log-On/blob/main/wiki/Schema/Log-On_Database_Schema.png)

