
_**users**_
 * `GET /api/users` - returns user info
 * `POST /api/users` - sign up a new user
 
_**session**_
 * `POST /api/session` - log in
 * `DELETE /api/session` - log out

_**albums**_
 * `GET /api/albums` - returns all albums
 * `GET /api/albums/:album_id` - returns a song of an album

_**songs**_
+ `GET /api/songs` - returns all songs
+ `GET /api/songs/:song_id` - returns a single song


_**playlists**_
   + `GET /api/playlists` - returns relevant playlists
   * `GET /api/playlists/:id` - returns single playlist
   + `POST /api/playlists` - creates a new playlist
   + `PATCH /api/playlists/:id` - edit a playlist
   + `DELETE /api/playlists/:id` - remove a playlist

_**artists**_
+ `GET /api/artists` - return artists
+ `GET /api/artists/:id` - return an artist show page
