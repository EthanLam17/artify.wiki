# Backend Routes

## `HTML`
- `GET` - `StaticPagesController#root`

# API Endpoints
## `users`
- `GET /api/users` - returns logged in user's home page (displays recently played albums, recently played songs, and user's playlists
- `POST /api/users` - new user sign up page (form)

## `session`
- `POST /api/session` - sign user into session 
- `DELETE /api/session` - sign user out of session

## `song`
- `GET /api/songs/:id` - return specific song

## `album`
- `GET /api/albums/:id` - return specific album

## `artist`
- `GET /api/artists/:artist_id` - return specific artist information, including albums/singles


## `playlist`
- `GET /api/playlists` - return all playlists
- `GET /api/playlists/:playlist_id` - return selected playlist
- `POST /api/playlists` - creates new playlist and saves it
- `PATCH /api/playlists/:id` - edits existing playlist and saves it
- `DELETE /api/playlists/:id` - deletes existing playlist


