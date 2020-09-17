# HTML 
* `GET/` `StaticPagesController#root 
# API Endpoints 
## users
* `GET /api/users` -returns artists for search function 
* `POST /api/users` - Signing up as user or fan
## session 
* `POST /api/session` -logging in 
* `DELETE /api/session` -log out 
## albums 
* `POST /api/albums` - creates a new album 
* `GET /api/albums` - returns all albums 
* `GET /api/albums/:id` - return an album 
* `PATCH /api/albums/:id` - edit an album 
* `DELETE /api/album/:id` - remove an album 
## tracks
* `POST /api/tracks` - creates a new track
* `GET /api/tracks` - returns all tracks
* `GET /api/tracks/:id` - return a track
* `PATCH /api/tracks/:id` - edit a track
* `DELETE /api/tracks/:id` - remove a track 
## wishlist 
* `POST /api/wishlist/`