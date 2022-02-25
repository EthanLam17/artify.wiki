# Frontend Routes and Components


- Root
  + App
    - `SideNavBar`
      + Main section - `Home`, `Search`, `Create Playlist`, `Liked Songs`
      + Playlist section - Playlists get added to this display as they are created
    - `[Main Component]`


**If not logged in**
- `/` - Splash page
  + `/login` 
    - `login` form
  + `/signup` 
    - `signup` form

**If logged in (Main Component)** - These components will render alongside the SideNavBar
- `/home`
- `/search` - search for artist/song
  + `SearchIndex` - Immediate output from user search input
    - `SearchSongItem`
    - `SearchAlbumItem`
    - `SearchArtistItem`

- `/playlists/:playlistId` -  Displays playlist
  + `PlayListIndex` 
  + `PlayListIndexItem`

- `/artists/:artistId` - Displays artist albums, songs, related material
  + `ArtistIndexItem`
  
- `/albums/:albumId` - Displays album songs, artist, song lengths
  + `AlbumIndex`
  + `AlbumIndexItem`

- `SongIndexItem` - Songs do not have their own pages. Song components are always show on the screen however which users can interact with. 
