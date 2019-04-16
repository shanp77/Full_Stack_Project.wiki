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
  * ArtistMainPage
* /artists/:artistId/album/:albumId
  * ArtistAlbumPage
* /search
  * SearchResults page
