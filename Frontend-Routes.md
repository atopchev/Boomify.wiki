### _Component hierarchy:_

 > Root
*  > App
   *    > Side Nav Bar
   *    > Bottom Music Player
   *   > Central Main Content


<br></br>

### _user auth:_
| route | components |
|---|---|
| `/` | `Splash` |
| `/login` | `SessionForm` |
| `/signup` | `SessionForm` |

### _main content - browse_
| route | components |
|---|---|
| `/browse/featured` | `FeaturedIndex`, `PlaylistIndexItem`, `ArtistIndexItem` | ***
| `/browse/playlists` | `PlaylistIndex`, `PlaylistIndexItem` |
| `/browse/tracks` | `TracksIndex`, `TracksIndexItem` |
| `/browse/artists` | `ArtistIndex`, `ArtistIndexItem` |
| `/browse/albums` | `AlbumsIndex`, `AlbumsIndexItem` |

### _main content - collection_
| route | components |
|---|---|
| `/collection/tracks` | `TracksIndex`, `TracksIndexItem` |
| `/collection/playlists` | `PlaylistIndex`, `PlaylistIndexItem` |
| `/collection/artists` | `ArtistIndex`, `ArtistIndexItem`  |
| `/collection/albums` | `AlbumsIndex`, `AlbumsIndexItem` |

### _main content - show pages_
| route | components |
|---|---|
| `collection/playlists/new` | `CreatePlaylistForm` |
| `/playlists/:playlistId` | `PlaylistShow` |
| `/albums/:albumId` | `AlbumShow` |
| `/search` | `SearchForm` |
| `/search/results/:queryString` | `SearchForm` |

### _users:_
| route | components |
|---|---|
| `/user/:userId`| `UserShow` |