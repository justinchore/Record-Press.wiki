Components are organized as follows: 
* `Root`
   *`App`
     * `NavBar` (Logo, search bar, account) 
     * (main component) 

The following routes, defined in `App` will render component under `NavBar` 

*  `/`
   * `HomePage`
* `/signup`
   * `SessionFormNew`
* `/login`
   * `SessionForm`
* `/artist/:artistId/releases 
   * `ArtistBar` (+add) 
   * `ReleaseShow` 
* `/artist/:artistId/dashboard 
   * `ArtistBar` (+add) 
   * `ActivityPage`? (Bonus) 
* `/artist/:artistId/new_album 
   * `ArtistBar`
   * `AlbumForm`
   * `TrackForm`
* `/artist/:artistId/new_track
   * `ArtistBat`
   * `TrackForm`
* `/search/genre_name` 
   * `ArtistIndex`
   * `ReleaseIndex` 
* `/artist/track/track_name`
   * `ReleaseShow`
   * `DownloadTrack (modal)`
* `/artist/album/album_name` 
   * `ReleaseShow`
   * `DownloadAlbum`

