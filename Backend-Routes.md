# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns single `user` information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `songs`
* `GET /api/songs` - returns all `song` information
* `GET /api/songs/:id` - returns one `song` information
### `albums`
* `GET /api/albums` - returns all `album` information
* `GET /api/albums/:id` - returns one `album` information
### `playlists`
* `GET /api/playlists` - returns all `playlist` information
* `GET /api/playlists/:id` - returns one `playlist` information
* `POST /api/playlists` - create `playlist`
* `DELETE /api/playlists/:id` - delete `playlist`
### `artists`
* `GET /api/artists` - returns all `artist` information
* `GET /api/artists/:id` - returns one `artist` information
### `playlist_songs`
* `POST /api/playlist_songs` - add song to playlist
* `DELETE /api/playlist_songs/:id` - remove song to playlist
### `playlist_follows`
* `POST /api/playlist_follows` - add follow to playlist for user
* `DELETE /api/playlist_follows/:id` - delete follow to playlist for user
### `user_follows`
* `POST /api/user_follows` - add follow to user for user
* `DELETE /api/user_follows/:id` - delete follow to user for user
### `song_saves`
* `POST /api/song_saves` - add saved song to collection
* `DELETE /api/song_saves/:id` - delete saved song from collection
### `album_saves`
* `POST /api/album_saves` - add saved album to collection
* `DELETE /api/album_saves/:id` - delete saved album from collection

