# Sample State

```js
{
  entities: {
    artists: {
      1: {
        id: 1,
        name: "The Beatles",    
      },
      5: {
        id: 5,
        name: "Tree River",    
      }
    },
    albums: {
      1: {
        id: 1,
        name: "Abbey Road",
        releaseDate: "1969-09-26"
        artistId: 1,
        description: "Abbey Road is the eleventh studio album by English rock band the Beatles, released on 26 September 1969 by Apple Records. The recording sessions for the album were the last in which all four Beatles participated.",
        upc_ean: "YEX.749",
        catalog_number: "PCS7088",
        img_url: "./assets/img/albums/album_1.jpg",
        published_state_id: 1,
        genre_ids: [1]
      },
      2: {
        id: 2,
        name: "Dark Matter",
        releaseDate: "2016-12-09"
        artistId: 5,
        description: "Produced and mixed by Greg Dunn...",
        upc_ean: "",
        catalog_number: "",
        img_url: "./assets/img/albums/album_2.jpg",
        published_state_id: 1,
        genre_ids: [10, 17, 67, 69]
      },
      3: {
        id: 3,
        name: "Inward",
        releaseDate: "2014-12-30"
        artistId: 5,
        description: "Produced, mixed and mastered by T.J. Lipple...",
        upc_ean: "",
        catalog_number: "",
        img_url: "./assets/img/albums/album_3.jpg",
        published_state_id: 1,
        genre_ids: [10, 17, 67, 69]
      }
    },
    tracks: {
      25: {
        id: 25,
        album_id: 3,
        track_order: 1,
        name: "Echo Park",
        duration: "02:37",
        lyrics: "Well the sun set down in Echo Park...",
        releaseDate: "",
        bonusTrack: false,
        featured: true
      },
      26: {
        id: 26,
        album_id: 3,
        track_order: 2,
        name: "Mountains",
        duration: "04:02",
        lyrics: "In mountains, I find the ancient piece of mind...",
        releaseDate: "",
        bonusTrack: false,
        featured: false
      },
      27: {
        id: 27,
        album_id: 3,
        track_order: 3,
        name: "I Am",
        duration: "03:58",
        lyrics: "I am my hands...",
        releaseDate: "",
        bonusTrack: false,
        featured: false
      },
    },
    genres: {
      1: {
        id: 1,
        name: "rock"
      },
      10: {
        id: 10,
        name: "alternative"
      },
      17: {
        id: 17,
        name: "indie folk rock"
      },
      67: {
        id: 67,
        name: "brooklyn"
      },
      69: {
        id: 69,
        name: "emo"
      },
    }
    users: {
      1: {
        id: 1,
        username: "jtdespinosa",
        pro_account: true        
      }
    }
  },
  ui: {
    loading: true/false,
    sorting: // order tracks by track_order,
    featured: // featured track is loaded in the player by default
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}
```