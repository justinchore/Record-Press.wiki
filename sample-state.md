```js 
{ 
   entities: { 
     users: {
       1: {
          id: 1, 
          username: "bobdylan",
          is_artist?: true, 
          fan_account_id: 1,
          email: "bobdylan@asdf.com",
          location: "Los Angeles, California", 
          genre: "Folk"
       }, 

       2: {
          id: 2, 
          username: "weezyfbaby", 
          is_artist?: true, 
          fan_account_id: 45, 
          email: "thecarter3@fdsa.com", 
          location: "New Orleans, Louisiana", 
          genre: "Rap"
       }, 
       75: {
          id: 75
          username: "amasonsweden",  
          is_artist?: true, 
          email: "amasoniscool@agjd.com", 
          location: "Portland, Oregon", 
          genre: "Indie Pop", 
       } 
       13: {
          id: 1, 
          username: "bobbylikes", 
          is_artist?: false 
          email: "bobdylan@asdf.com", 
          location: "Los Angeles, California" 
          wishlist_id: 45
       } 
       45: { 
          id: 45, 
          username: "fanwayne", 
          is_artist?: false,
          email: "thecarter3@fdsa.com", 
          location: "New Orleans, Louisiana", 
          wishlist_id: 23 
       }
       6: { 
          id: 6, 
          username: "frannylovesbands", 
          is_artist: false,
          email: "franbanman@123.com", 
          location: "Houston, Texas", 
          wishlist_id: 3
       }
     }
     albums: {
       1: {
          id: 1,
          title: "Amason", 
          artist_name: "Amason", 
          artist_id: 75, 
          album_notes: "Songs about love, loss, and everything in between",
          credits: "vocals on "trifecta": Damien Jurado", 
          release_date: "10/23/12", 
          public: true, 
          album_artwork: "monalisa_distorted.jpg",
          wishlists: [23, 3]
          price: 7.00    
          }
       34: {
          id: 34
          title: "Bringing it All Back Home", 
          artist_id: 1, 
          artist_name: "Bob Dylan"
          album_notes: "One of the greatest folk albums every released", 
          credits: "guitars: Robert Johnson, drums: Kenny Clarke", 
          release_date: "2/4/2010", 
          public: true, 
          album_artwork: "motorcycle.jpg", 
          wishlists: [3]
          price: 3.00 
          }
       902: {
          id: 902
          title: "The Carter III", 
          artist_id: 2, 
          artist_name: "Lil Wayne" 
          album_notes: "Lil Wayne comes back for the third time with straight fire", 
          credits: "produced by DJ Khaled", 
          release_date: "2/20/2020", 
          public: true,
          album_artwork: "rollsroyce.jpg", 
          wishlists: [45, 3]  
          price: 12.00
       }
     }   
     tracks: {
       51: {
            id: 51, 
            album_id: 902, 
            artist_id: 2, 
            title: "Receipt Please", 
            duration: "03:43", 
            price: 0.50, 
            song_artwork: "receipt.jpg", 
            song_notes: "Lil Wayne tells a story about a past love in this rap classic",
            credits: "production: DJ Khaled, vocals: Alicia Keys", 
            public: true
            file_format: "wav" 
            released_date: "2/20/2020", 
            lyrics: "I've got to hold on, hold on to my receipt...",  
            wishlists: []
        } 
        22: {
            id: 22, 
            album_id: 1, 
            artist_id: 75, 
            title: "Golden", 
            duration: "04:23", 
            price: 0.50, 
            song_artwork: "sunset.jpg", 
            credits: "lyrics, music, production by Amanda Bergman", 
            public: true
            file_format: "wav" 
            released_date: "10/23/12"
            wishlists:[]
        }
      }
      wishlists: {
        3: {
           owner_id: 3, 
           album_ids: [34, 1, 902], 
           song_ids: [], 
        } 
      }
   },
   ui: {
     music_player: true, 
     log_in_for_downloads: true(modal) 
     purchasing_modal: true 
   },
   errors: {
    login: ["Incorrect username/password combination"],
   },
   session: { currentUserId: 1}
}

