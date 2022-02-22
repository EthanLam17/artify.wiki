# Frontend Routes and Components


- Root
  + App
    - `SideNavBar`
      + Main section - `Home`, `Search`, `Create Playlist`, `Liked Songs`
      + Playlist section - Playlists get added to this display as they are created
    - `[Main Component]`


**If not logged in**
- `/` - Splash page
- `/login` - login
- `/signup` - signup

**If logged in (Main Component)** - These components will render alongside the SideNavBar
- `/home`
- `/search` - search for artist/song
- `/playlist/:playlistId` -  Displays playlist
- `/artist/:artistId` - Displays artist albums, songs, related material
- `/album/:albumId` - Displays album songs, artist, song lengths


