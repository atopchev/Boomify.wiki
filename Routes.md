
_**users**_
 * GET /api/users - returns user info
 * POST /api/users - sign up a new user
 * session
 * POST /api/session - log in
 * DELETE /api/session - log out
 * albums
 * GET /api/albums - returns all albums
 * GET /api/album_id/song_id - returns a song of an album

_**songs**_
+ GET /api/songs - returns all songs
+ GET /api/songs/:id - returns a single song

_**playlists**_
   + GET /api/playlists - returns relevant playlists (filtered by data/params)
   * GET /api/playlists/:id - returns single playlist
   + POST /api/playlists - creates a new playlist
   + PATCH /api/playlists/:id - edit a playlist
   + DELETE /api/playlists/:id - remove a playlist

_**playlist_song_mapping**_
+ POST /api/playlist_song_mapping - adds song to playlist
+ DELETE /api/playlist_song_mapping/:id - remove song from playlist

_**artists**_
+ GET /api/artists - return artists
+ GET /api/artists/:id - return a single artist
+ GET /api/artist_id/album_id - returns an album of an artist
+ GET /api/artist_id/album_id/song_id - returns a song of an album of an artist