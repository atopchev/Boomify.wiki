```javascript
{
 entities: {
    users: {
      1: {
         id: 1, 
         email: "cooldood123@gmail.com",
         passwordDigest: "1AlkajASH1238iuow384uljdf",
         sessionToken: "Fks7jdf65oA8SDhknd304897", 
         profileImgUrl: "http://google.com/images/sloth/123456"
         }
    },
    songs: {
      1: {
         id: 1, 
         name: "Hey Jude",
         albumId: 1,
         artistId: 1, 
         length: "1:23" 
         },
      2: {
         id: 2, 
         name: "Help!",
         albumId: 2,
         artistId: 1, 
         length: "1:23" 
         }
    },
    favorites: {                                        
      1: {                                                   
         userId: 1, 
         songId: [ 1 , 2 , 5, 9 ]
         }
    },
    albums: {
      1: {
         id: 1, 
         name: "Abbey Road",  
         artistId: 1, 
         year: 1969
         },
      2: {
         id: 2, 
         name: "Yellow Submarine",  
         artistId: 1, 
         year: 1969
         }
    },
    playlists: {
      1: {
         id: 1, 
         name: "Study Jams",  
         userId: 1, 
         }
    },
    songMappings: {
      1: {
         playlistId: 1,
         songId: 1,
         }
    }
    myFollowers: {
      1: {
         followeeId: 1,
         followerId: 1
         }
    },
 },
 session: {
    currentUser : username
    },
 errors: {
   sessionErrors : [ "Invalid Username" ]
   playlistsErrors : [ "Can't leave playlist name blank" ]
   }
}
``` 