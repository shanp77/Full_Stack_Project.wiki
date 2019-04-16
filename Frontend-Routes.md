# Frontend Routes

Components are organized in the following manner:

* Root
  * App
    * NavBar
    * (main components go here)
    * Footer

Individual routes for the main components, between NavBar and Footer:

* /
  * Splash 

* /signup
  * Session Form

* /login
  * Session Form

* /artists/:artistId
  * ArtistShow
  * AlbumIndex

* /artists/:artistId/album/:albumId
  * ArtistShow
  * AlbumShow

* /artists/new
  * ArtistForm

* /artists/edit
  *ArtistForm

* /albums/new
  * AlbumForm

* /albums/:albumId/edit
  * AlbumForm

* /search
  * SearchResults page
