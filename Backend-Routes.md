# Backend Routes

## Html

* GET / - api/root/root 

## API Endpoints

### users
* POST /api/users - creates a new user
* DELETE /api/users - delete a user

### session
* POST /api/session - sign in
* DELETE /api/session - sign out

### artists
* GET /api/artists/:id - return the artist information
* POST /api/artists - create a new artist
* PATCH /api/artists/:id - edit an existing artist
* DELETE /api/artists/:id - delete an existing artist

### albums
* GET /api/albums - return all albums for given params(artist)
* GET /api/albums/:id - return album information
* POST /api/albums - create new album
* PATCH /api/albums/:id - edit existing album
* DELETE /api/albums/:id - delete existing album

### tracks
* GET /api/tracks - return all tracks for given params(album, artist)
* GET /api/tracks/:id - return track information
* POST /api/tracks - create/upload new track
* PATCH /api/tracks/:id - edit existing track
* DELETE /api/tracks/:id - delete existing track

### tags
* POST /api/tags