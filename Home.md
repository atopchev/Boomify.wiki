# Schema:
------------
***




Welcome to the Boomify wiki!

-----------
Users
-----------
id | username | password_digest | session_token | img_url

-----------
songs
-----------
id
name
artist_id
album_id
year

-------------
favorited_songs
--------------
user_id
song_id

------------
albums
------------
id
artist_id

------------
playlists
------------
id
name
user_id

----------------------
playlist_song_mapping
----------------------
playlist_id
song_id

---------------------
my_followers
---------------------
my_user_id
follower_user_id



