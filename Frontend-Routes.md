Components are organized as follows: 
* `Root`
   *`App`
     * `NavBar` (Logo, search bar, account) 
     * (main component) 

The following routes, defined in `App` will render component under `NavBar` 
*  `/`
   * `Splash`
      * `SearchNavBar` (Main search bar) 
      * `SellingRightNow` (Row of Releases, each a player) 
      * `DiscoverIndex`(Discover Music Component by Genre) 
        * `DiscoverFilterBar`(Sets filters for releases) 
        * `ReleasesIndex`(Shows the releases, each one is a player -> when clicked, `SingPlayer` changes)
        * `SinglePlayer`(Contains bigger artwork, additional Information) 
        * `IndexNav`(1, 2, 3, 4, 5, ....) 
      * `MainFooter`

* `/genres/:genreId`
   * `GenreShow`
      * `SearchNavBar` (Main search bar)
      * `GenreBanner` (Genre Name, Design, Info) 
      * `GenreHighlights`(Don't know about this yet) 
      * `GenreReleases`(Shows releases in the Genre) 
      * `FooterMusicPlayer`

* `/artists/:artistId/albums/:albumsId`
   * `ReleasePage`
      * `SearchNavBar`(Main search bar) 
      * `ArtistBanner`(Artist Banner -> they upload) 
      * `TitleAndArtist`(Release Title and Artist Name)  
      * `MusicPlayer`(Main Music Player) 
      * `DownloadLinkInfo`(Download Format Info and Link)
      * `ArtistInfo`(Side Bar - Profile Picture, other releases) 
      * `ReleaseDetails`(Additional Release Notes - credits, notes) 
      * `TrackList` (Each Track a Link to Play) 

* `/artists/:artistId/tracks/:trackId`
   * `ReleasePage` 
      * `SearchNavBar`(Top bar) 
      * `ArtistBanner`
      * `TitleAndArtist`(Release Title and Artist Name) 
      * `MusicPlayer`(Main Music Player) 
      * `DownloadLinkInfo`(Download Format Info and Link) 
      * `ArtistInfo`(Side Bar - Profile Picture, other releases) 
      * `ReleaseDetails`(Additional Release Notes - credits, notes) 

* `/artists/:artistId/albums/:albumId/download`
   * `DownloadPage`
      * `SearchNavBar`(Top bar)
      * `ArtistBanner`
      * `DownloadDetails'(Artwork of release, Title and Artist, Formats) 

* `/artists/:artistId/tracks/:trackId/download`
   * `DownloadPage`
      * `SearchNavBar`(Top bar)
      * `ArtistBanner`
      * `DownloadDetails'(Artwork of release, Title and Artist, Formats) 

* `/login` 
   * `LoginForm`
   * `MainFooter` 

* `/signup/fan` (FAN ACCOUNT) -> modal 

* `/signup/artist` (ARTIST ACCOUNT) 
   * `AristSignupForm`
   * `MainFooter`

* `/signup/artist/welcome` (RENDERS AFTER `ArtistForm` is SUBMITTED) 
   * `ArtistWelcomeForm` (Genre and Location)   

* `/artist/artistId/dashboard`
   * `ArtistWelcomePage` (Kind of like a dashboard? Should I make this just the artists's releases page?) 


