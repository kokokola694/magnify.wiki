# Database Schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string |	not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `image_url` | string | |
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
| `image_url` | string | |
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
## `follows`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `followed_id` | integer | not null, indexed, foreign key |
| `follower_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `follower_id` and `followable_id`
* `follower_id` and `followed_id` reference `users`
## `saves`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `savable_id` | integer | not null, indexed, foreign key |
| `savable_type` | string | not null |
| `saver_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* Polymorphic association joins table
* index on `saver_id` and `savable_id`
* `savable_id` references `songs`, `artists`, `albums`, and `playlists` (determined by `savable_type`)
* `saver_id` references `users`