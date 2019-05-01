## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### _users_
 + `GET /api/users` - returns user info
 + `POST /api/users` - sign up a new user
 
### _session_
 + `POST /api/session` - log in
 + `DELETE /api/session` - log out


### _albums_
 + `GET /api/albums` - returns all albums
 + `GET /api/albums/:album_id` - returns a song of an album

### _songs_
 + `GET /api/songs` - returns all songs
 + `GET /api/songs/:song_id` - returns a single song


### _playlists_
   + `GET /api/playlists` - returns relevant playlists
   + `GET /api/playlists/:id` - returns single playlist
   + `POST /api/playlists` - creates a new playlist
   + `PATCH /api/playlists/:id` - edit a playlist
   + `DELETE /api/playlists/:id` - remove a playlist

### _artists_
 + `GET /api/artists` - return artists
 + `GET /api/artists/:id` - return an artist show page
