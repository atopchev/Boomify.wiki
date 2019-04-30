
`user`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer | primary key, index, not null |
| `username` | string | index, unique, not null |
| `password_digest` | string | index, not null |
| `session_token` | string | index | 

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

`favorited_songs`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `song_id` | integer |  index, not null, foreign key |
| `user_id` | string |  index, not null, foreign key |
 
* `song_id` references the `song` table
* `user_id` references the `user` table

`albums`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer |  index, primary key, not null |
| `name` | string | not null  |
| `artist_id` | integer |  index, not null, foreign key |
| `year` | integer | | 

* `artist_id` references the `artist` table

`playlists`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `id` | integer |  index, primary key |
| `name` | string | not null |
| `user_id` | integer |  index, not null, foreign key |

* `user_id` references the `user` table

`playlist_song_mapping`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `playlist_id` | integer |  index, not null, foreign key |
| `song_id` | integer |  index, foreign key |

* `playlist_id` references the `playlist` table
* `song_id` references the `song` table

`my_follows`
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| `my_user_id` | integer |  index, not null, foreign key |
| `follower_user_id` | integer |  index, not null, foreign key |

* `my_user_id` references the `user` table
* `follower_user_id` references the `user` table



