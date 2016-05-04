# Schema for requests and responses

All communication will be done with JSON. 

Communication from the server needs: 
[a descriptive status code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
error: true or false 
message: An brief error message describing what went wrong or null if it went fine
data: the data being sent. 

Communication from the client needs to include the authentication token in the headers for all unauthorized routes. 


# UNAUTHORIZED ROUTES

## _/users/_

### 'POST' MVP

This route is used for creating a new user's account. 

The response should indicate whether the attempt was successful and give back data on the user

#### request fields:
###### username 
(_String_) The user's desired username
###### email 
(_String_) The user's desired email
###### password 
(_String_) The user's password 

#### response body fields:
###### error 
(_Boolean_) Whether the post was unsuccessful.

###### message 
(_String_) A meaningful error message, null if 'error' field is false.

###### authToken 
(_String_) The authorization token to use for subsequent requests. 

###### user 
(_Object_) See 'GET' _/users_, null if 'error' field is true.


### 'GET'  MVP

This is the login route--a get request is made to /users with a password and username/email encoded using the [basic http protocol](https://en.wikipedia.org/wiki/Basic_access_authentication). 

The response should contain an authentication token that can be sent along with subsequent requests as well as a a list of the user's games and friends for the home screen. 

#### request headers
 [Authentication information will be sent using basic authentication as a header.](https://en.wikipedia.org/wiki/Basic_access_authentication#Client_side)

#### request fields
(_null_) This is a 'GET' request, so it has no request body.


#### response body fields
###### error 
(_Boolean_) Whether the request was unsuccessful.

###### message 
(_String_) A meaningful error message, null if 'error' field is false.

###### authToken 
(_String_) The authorization token to use for subsequent requests. 

###### user 
(_Object_) This object should contain the following properties:
* username (_String_) The player's username. 
* friends (_Array_) Array elements should be _Objects_ with properties:
  * username: (_String_) The username of the friend.
  * id: (_String_) the database id of the friend.
* games (_Array_) Array elements should be _Objects_ with properties:
  * otherPlayerUsername (_String_) The username of the other player, or their email if the game is pending. 
  * status (_String_) _('complete', 'pending', 'inProgress')_ Should be either 'complete' (if the game is over), 'inProgress' (if the game has started but isn't over), or 'pending' (if the invited player hasn't created an account yet).
  * id (_String_) The database id of a game.
  * lastUpdated (_Date_) The date of the last change made to the game, or the creationDate of the game if the game is pending. 
* id (_String_) The database id of the current player.





## _/board_

### 'GET' MVP
This is the request that will be made when someone loads the page for the first time to grab the game board. 

#### request fields:
(_null_) This is a 'GET' request, so it has no request body.

#### response body fields:
###### error 
(_Boolean_) Whether the request was unsuccessful.

###### message 
(_String_) A meaningful error message, null if 'error' field is false.

###### board 
(_Object_) An object with the following structure: {node_id: {
                                                              'taxi': [node_id1, node_id2...], 
                                                              'bus': [...],
                                                              'underground': [...],
                                                              'river': [...],
                                                              }
                                                    }.


# AUTHORIZED ROUTES (Require an auth token)


## _/games/_

### 'POST' MVP
This will be used to create a new game. Information included with this request will be the ids of the two players involved and which one has been assigned to which role (mr. x vs. the detectives). If a game invitation is being sent to someone without an account, one of the id fields will be null, an email invitation needed flag will be set to true, and the email address of the person being invited will be included in the request. 

The response should provide the id of the new game, the starting placement of the players, which users are responsible for which players, 

#### request fields:

###### otherPlayer:
(_String_) The email of an invited player, or the database id of a player who is already friends with this user. 

###### gameCreatorIsMrX:
(_Boolean_) If false, the otherPlayer should be assigned the Mr. X role and the player should be assigned to the detectives, otherwise the user making the request should be made Mr. X. 

#### response body fields:
###### error 
(_Boolean_) Whether the request was unsuccessful.

###### message 
(_String_) A meaningful error message, null if 'error' field is false.

###### game 
See 'GET' _'/games/:gameId/'_, the response should be identical with the exception of error messages. Also, the turns array will be of length 1, detailing only the position of the initial players. 






## _/games/:gameId/_

## 'GET' MVP
This will be used during 2-player mode to determine whether the other player has moved yet. Also, if a player 

The response should include the date of the last update made to the game and the full turns array for the game. 

#### request fields:
(_null_)

#### response body fields:
###### error 
(_Boolean_) Whether the request was unsuccessful.

###### message 
(_String_) A meaningful error message, null if 'error' field is false.

###### game
(_Object_) A full representation of the game. It should have properties:
* turns (_Array_) An array of turns, of type _Object_. For a post request, there should be only one turn present inside dictating the initial positions. Each turn has properties:
  * det1: (_Object_) This should have properties: 
     *  node (_String_) The id of the node on the board that player occupies, or null if they haven't gone yet in this turn.
     *  tokens (_Object_) This has properties _'taxi', 'bus', 'metro', and 'black'_, each of which are equal to the number of those tokens the user has. 
  * ... 
  * mrX: (_Object_) Same as for the detectives.
  * currentPlayer: (_String_) The string representation of the player whose turn it is, _e.g._ 'det1'. 
* id (_String_) The database id of this game
* players (_Array_) Official confirmation of this data type is pending. 
* status: (_String_) _('complete', 'pending', or 'inProgress')_ Whether the game is over and someone has one, created but one of the players has been invited but doesn't have an account yet, or has been created but isn't over yet. 
* winner: (_String_) The userId of the player that won the game, or null if the game is pending or inProgress
* currentPlayer: (_String_) The _String_ representation of the player whose turn it is, _e.g._ 'det1'. 

## _/games/:gameId/rounds/_

## 'POST' MVP
Requests will be made to this route to update the game in the database every time a user makes a move. Requests will include the player being moved, the token that was spent, and the node that they moved to. 

The response should include whether the move was successful or invalid as well as whether the game has now ended (because someone collided w/ mr. x)

#### request fields:
###### player 
(_String_) The string representation of the player trying to make the move, _e.g._ 'mrX'
###### nodeId
(_String_) The database id of the node that the player tried to move to. 
###### tokenType
(_String_) _('taxi', 'bus', 'metro', or 'black')_ The type of token the player used to pay for their movement. 

#### response body fields:
###### error 
(_Boolean_) Whether the request was unsuccessful.

###### message 
(_String_) A meaningful error message, null if 'error' field is false.

###### round 
(_Object_) The updated database representation of the current round, or a fresh round object if the posted move was the last move in that round and a new round needs to begin. It has properties: 
* det1: (_Object_) This should have properties: 
   *  node (_String_) The id of the node on the board that player occupies, or null if they haven't gone yet in this turn.
   *  tokens (_Object_) This has properties _'taxi', 'bus', 'metro', and 'black'_, each of which are equal to the number of those tokens the user has. 
* ... 
* mrX: (_Object_) Same as for the detectives. 
