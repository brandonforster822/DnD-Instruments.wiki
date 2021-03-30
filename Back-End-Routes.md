## USERS
* Get User: GET /api/users
* Login: POST /api/session
* Sign-up: POST /api/users
* Logout: DELETE /api/session

## HOME PAGE
* Home page: GET /api/home

## CHARACTERS
* Get all characters: GET /api/characters
* Get specific characters: GET /api/characters/:id
* Add Character: POST /api/characters
* Remove Character: DELETE /api/characters

## MAPS
* Get all maps: GET /api/maps
* Get specific maps: GET /api/maps/:id
* Add map: POST /api/maps
* Delete map: POST /api/maps

## SEARCH
* Send search query to back end and populate redux store: POST /api/search/:query