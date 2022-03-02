# Sample State
```js
{
    entities: {
        users: {
           1: {
               id: 1,
               username: "ethanlam17",
               email: "ethanlam0@yahoo.com",
           }, 
           2: {
               id: 2,
               username: "mynameis",
               email: "seconduser@gmail.com"
           }
        },
        songs: {
            1: {
                id: 1,
                songTitle: "Bestie",
                albumId: 0,
                
            },
            2: {
                id: 2,
                songTitle: "Swervin",
                albumId: 2,
                
            },
            3: {
                id: 3,
                songTitle: "Say A'",
                albumId: 1,
            }
        },
        artists: {
            1: {
                id: 4,
                artist_name: "A Boogie wit da Hoodie",
                genre: "hiphop"
            }
        },
        playlists: {
            1: {
                id: 1,
                playlistName: "Liked Songs",
                userId: 1,
            }
        },
        albums: {
            1: {
                id: 1,
                albumTitle: "The Bigger Artist",
                artistId: 4,
            },
            2: {
                id: 2,
                albumTitle: "Hoodie SZN",
                artistId: 4,
            }
        },
        playlist_songs: {
            1: {
                id: 1,
                playlist_id: 1,
                song_id: 1
            },
            2: {
                id: 2,
                playlist_id: 1,
                song_id: 2
            }
        },
        artist_songs: {
            1: {
                id: 1,
                artist_id: 11,
                song_id: 1
            },
            2: {
                id: 2,
                artist_id: 4,
                song_id: 1
            },
            3: {
                id: 3,
                artist_id: 12,
                song_id: 1
            }
        }
    },
    errors: {
        login: ["Invalid email/password"]
    },
    session: {currentUserId: 1}
}
```