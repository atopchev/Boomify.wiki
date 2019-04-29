
Users
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| id | integer | index |
| username | string | index |
| password_digest | string | index |
| session_token | string | index | 

Songs
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| id | integer |  index |
| name | string |   |
| artist_id | integer |  index |
| album_id | integer | index | 
| length | string |  | 

Favorited Songs
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| song_id | integer |  index |
| user_id | string |  index |
 

Albums
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| id | integer |  index |
| name | string |   |
| artist_id | integer |  index |
| year | integer | | 


Playlists
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| id | integer |  index |
| name | string |  |
| user_id | integer |  index |

Playlist Songs Mapping
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| playlist_id | integer |  index |
| song_id | integer |  index |

My Follows
-
| column name  | data type | details |
| ------------- | ------------- | ----|
| my_user_id | integer |  index |
| follower_user_id | integer |  index |




