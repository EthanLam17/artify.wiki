# MVP List

Artify, a Spotify clone, is a audio streaming platform that allows users to download and stream music, customize playlists, and discover both popular and discreet music. 

## 1. Hosting on Heroku (0.5 Days: 02/25/22)


## 2. Splash / Authentication (2 Days: 02/26/22 - 02/27/22)
  - Landing page from navigating to the root route will bring users to a page where they can log-in, sign-up for an account, or use a free trial for access to the site.
  - When signing up, users will be required to input a valid email address, a valid password, verify the password, and successfully press the create account button
  - When logging in, users will be required to input the correct email/password combination that exists in the database. Failure to do so will yield error messages. 
  - If user is already logged in, user will be brought to splash page which contains a button leading to user's dashboard
  - Displays errors:
    + Invalid email/password combination 


## 3. Music Features (3 Days: 02/28/22 - 03/02/22)
  - When there is a current song, users will be allowed the following API's regarding the song:
    + Start song
    + Stop song
    + Like song (Adds song to default playlist: "Liked Songs")
    + Add song to playlist
    + Adjust song volume
    + Adjust song slider
  - Display "Song Name", "Artist Name", and "Song Art" / "Album Art" (Displays album art if available, otherwise displays Song Art)

## 4. Song Options (2 Days: 03/03/22 - 03/04/22)
  - Clicking on song's options yield the following actions:
    + Add song to playlist: "Add to Playlist"
    + Navigate to Artist: "Go to Artist"
    + Navigate to Album: "Go to Album"
    + Add song to playlist: "Add to Playlist"
  - Playlist Options
    - Add to existing playlist or add to new playlist
  

## 5. Dashboard / Playlist CRUD (4 days: 03/05/22 - 03/08/22)
  - Displays all songs for particular album, artist, or playlist (Liked Songs is a playlist)
    + Each row of a song includes: song art, title of song, artist name, album name, duration
  - Displays side navigation bar (home, search, liked songs, playlists)
  - Plays song (selected song becomes current song) when clicked on
  - Playlist CRUD: 
    + Create Playlist
    + Edit Playlist
    + Read (Display) Playlist
    + Delete Playlist


## 6. Search Artist/Song (2 days: 03/09/22 - 03/10/22)
  - Search by artist name, song name, or album name once user starts typing
  - Populated results link properly to artist/song/album
  - Plays song when clicked on

## 7. Production README (0.5 days)


## Bonus Features
  - Current song feature: Add song to queue
  - Current song feature: Toggle repeat playlist/song
