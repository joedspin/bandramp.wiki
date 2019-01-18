# Front End Routes
## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `AlbumIndex`
    + `Album`
+ `/discover`
  + `SearchBar`
  + `GenreBar`
+ `/users/:userId`
  + `ProfileComponent`
  + `AlbumIndex`
    + `Album`
+ `/albums/new`
  + `AlbumForm`
    + `/albums/:albumId`/tracks/`
    + `TracksForm`
+ `/albums/:albumId`
  + `AlbumShow`
    + `/albums/:albumId`/tracks/`
    + `TracksShow`
+ `/albums/:albumId/edit`
  + `AlbumForm`
    + `/albums/:albumId`/tracks/`
    + `TracksForm`