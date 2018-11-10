# Database Schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string |	not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username, unique: true`
* index on `session_token, unique: true`
## `songs`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `artist_id` | integer | not null, indexed, foreign key |
| `album_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `artist_id` and `album_id`
* `artist_id` references `artists`
* `album_id` references `albums`
## `playlists`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `image_url` | integer | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `author_id`
## `playlist_songs`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `playlist_id` | integer | not null, indexed |
| `song_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `playlist_id` and `song_id`
* `playlist_id` references `playlists`
* `song_id` references `songs`
## `albums`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `artist_id` | integer | not null, indexed, foreign key |
| `image_url` | string | |
| `year` | integer | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `artist_id`
* `artist_id` references `artists`
## `artists`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique |
| `image_url` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
## `playlist_follows`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `playlist_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id` and `playlist_id`
## `user_follows`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `follower_id` | integer | not null, indexed, foreign key |
| `followed_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id` and `friend_id`
* `follower_id` and `followed_id` reference `users`
## `song_saves`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `song_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
## `album_saves`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `album_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |