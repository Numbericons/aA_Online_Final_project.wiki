Backend Routes

HTML

GET / StaticPagesController#root

API Endpoints

users

GET /api/users - returns the user information of displayed album and for the User Search feature
POST /api/users - sign up

session
POST /api/session - log in
DELETE /api/session - log out

chirps
GET /api/albums - returns relevant albums (filtered by data/params)
GET /api/albums/:id - returns albums

playlists
GET /api/playlists - returns relevant playlists (filtered by data/params)
GET /api/playlists/:id - returns playlists

follows
POST /api/playlists/:playlist_id/follow - subscribe to a playlist
DELETE /api/playlists/:playlist_id/follow - subscribe to a playlist

Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view.