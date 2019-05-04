
`user`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer | primary key, index, not null |
| `username` | string | unique, not null, index |
| `email` | string | index, unique, not null |
| `password_digest` | string | index, not null |
| `session_token` | string | index, unique | 

- a `user` has many people they follow (`my_follows`)
- a `user` has many followers (`my_follows`)
- a `user` has many `playlists`
- a `user` has many songs they've favorited (`favorites`)

`artist`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer |  index, primary key, not null |
| `name` | string | index, not null |
| `artist_img` | string | |
* has many `songs` 
* has many `albums` 


`songs`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer |  index, primary key, not null |
| `name` | string |  not null |
| `artist_id` | integer |  index, not null, foreign key |
| `album_id` | integer | index, foreign key | 
| `length` | string | not null | 

* `artist_id` references the `artist` table
* `album_id` references the `album` table
* A `song` belongs to an artist and an album
* A `song` has many `favorites`
- A `song` has many `song_mappings`


`favorites`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer | not null, primary key, index |
| `song_id` | integer |  index, not null, foreign key |
| `user_id` | string |  index, not null, foreign key |
 
* `[song_id, user_id] unique: true`
* `song_id` references the `song` table
* `user_id` references the `user` table
- a `favorite` belongs to a song and a user.

`albums`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer |  index, primary key, not null |
| `name` | string | not null  |
| `artist_id` | integer |  index, not null, foreign key |
| `year` | integer | | 

* `artist_id` references the `artist` table
- An `album` belongs to an `artist` 
* An `album` has many `songs`


`playlists`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer |  index, primary key |
| `name` | string | not null |
| `user_id` | integer |  index, not null, foreign key |
* `[ name, user_id] unique: true`
* `user_id` references the `user` table
- A `playlist` belongs to a `user`
- A `playlist` has many `song_mappings`

`song_mapping`
---
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer | not null, primary key, index |
| `playlist_id` | integer |  index, not null, foreign key |
| `song_id` | integer |  index, foreign key, not null |
* `[ song_id, playlist_id] unique: true`
* `playlist_id` references the `playlist` table
* `song_id` references the `song` table
- a `song_mapping` belongs to a `playlist`
- `song_mapping` belongs to a `song`

`my_follows`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer | not null, primary key, index |
| `followee_id` | integer |  index, not null, foreign key |
| `follower_id` | integer |  index, not null, foreign key |
* `[ followee_id, follower_id] unique: true`
* `folowee_id` references the `user` table
* `follower_id` references the `user` table
- `my_follows` belongs to a `user`
- `follower_id` belongs to a `user`


