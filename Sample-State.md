```json
{
 entities: {
    users: {
      1: {
         id: 1, 
         email: "coolguy123@gmail.com",
         password_digest: 1AlkajASH1238iuow384uljdf,
         session_token: Fks7jdf65oA8SDhknd304897, 
         profile_img_url: "http://google.com/images/sloth/123456"
         }
    },
    songs: {
      1: {
         id: 1, 
         name: "Hey Jude",
         album_id: 1,
         artist_id: 1, 
         length: "1:23" 
         },
      2: {
         id: 2, 
         name: "Help!",
         album_id: 2,
         artist_id: 1, 
         length: "1:23" 
         }
    },
    favorited_songs: {                                         # ??? 
      1: {                                                     # ? 
         user_id: 1, 
         song_id: [ 1 , 2 , 5, 9 ]
         }
    },
    albums: {
      1: {
         id: 1, 
         name: "Abbey Road",  
         artist_id: 1, 
         year: 1969
         },
      2: {
         id: 2, 
         name: "Yellow Submarine",  
         artist_id: 1, 
         year: 1969
         }
    },
    playlists: {
      1: {
         id: 1, 
         name: "Study Jams",  
         user_id: 1, 
         }
    },
    playlist_song_mapping: {
      ?: {
         playlist_id: 1,
         song_id: 1,
         }
    }
    my_followers: {
      ?: {
         my_user_id: 1,
         follower_user_id: 1
         }
    },
    current_user : curr_username_here,
    session : {}
}
```   