# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `albums`
+ `GET /api/albums` - returns relevant albums (filtered by `data`/`params`)
+ `GET /api/albums/:id` - returns album
+ `POST /api/albums` - creates an album
+ `PATCH /api/albums/:id` - edit an album
+ `DELETE /api/albums/:id` - remove an album

### `albums`
+ `GET /api/albums` - returns relevant albums (filtered by `data`/`params`)
+ `GET /api/albums/:id` - returns album
+ `POST /api/albums` - creates an album
+ `PATCH /api/albums/:id` - edit an album
+ `DELETE /api/albums/:id` - remove an album

### `tracks`
+ `GET /api/tracks` - returns relevant tracks (filtered by `data`/`params`)
+ `GET /api/tracks/:id` - returns track
+ `POST /api/tracks` - creates a track
+ `PATCH /api/tracks/:id` - edit a track
+ `DELETE /api/tracks/:id` - remove a track