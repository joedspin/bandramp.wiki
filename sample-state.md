# Sample State

```js
{
  entities: {
    albums: {
      1: {
        id: 1,
        name: "Abbey Road",
        release_date: "1969-09-26"
        artist: 'The Beatles',
        description: "Abbey Road is the eleventh studio album by English rock band the Beatles, released on 26 September 1969 by Apple Records. The recording sessions for the album were the last in which all four Beatles participated.",
        upc_ean: "YEX.749",
        catalog_number: "PCS7088",
        img_url: "./assets/img/albums/album_1.jpg",
        published_state: true,
        genre_ids: [1],
        track_ids: [1, 2, 3, 4, 5, 6, 7],
        featured_track: 1,
        follow_ids: [6, 76, 444, 342]
      },
      2: {
        id: 2,
        name: "Dark Matter",
        release_date: "2016-12-09"
        artist: 'Tree River',
        description: "Produced and mixed by Greg Dunn...",
        upc_ean: "",
        catalog_number: "",
        img_url: "./assets/img/albums/album_2.jpg",
        published_state: true,
        genre_ids: [10, 17, 67, 69],
        track_ids: [14, 15, 16],
        featured_track: 14
        follow_ids: [255, 277, 998],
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
        release_date: "",
        bonus_track: false,
        genre_ids: [10, 17, 67]
      },
      26: {
        id: 26,
        album_id: 3,
        track_order: 2,
        name: "Mountains",
        duration: "04:02",
        lyrics: "In mountains, I find the ancient piece of mind...",
        release_date: "",
        bonus_track: false,
        genre_ids: [10, 17, 67]
      },
      27: {
        id: 27,
        album_id: 3,
        track_order: 3,
        name: "I Am",
        duration: "03:58",
        lyrics: "I am my hands...",
        release_date: "",
        bonus_track: false,
        genre_ids: [10, 17, 67]
      },
    },
    genres: {
      1: {
        id: 1,
        name: "rock",
        album_ids: [1]
      },
      10: {
        id: 10,
        name: "alternative",
        album_ids: [2, 3],
        track_ids: [25, 26, 27]
      },
      17: {
        id: 17,
        name: "indie folk rock",
        album_ids: [2, 3],
        track_ids: [25, 26, 27]
      },
      67: {
        id: 67,
        name: "brooklyn",
        album_ids: [2, 3],
        track_ids: [25, 26, 27]
      },
      69: {
        id: 69,
        name: "emo",
        album_ids: [2, 3],
        track_ids: [25, 26, 27]
      },
    }
    users: {
      1: {
        id: 1,
        username: "jtdespinosa",
        album_ids: [2, 3],
        track_ids: [25, 26, 27],
        follow_ids: [567, 589, 998]        
      }
    }
  },
  ui: {
    loading: true/false,
    featured: // featured track is loaded in the player by default
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { current_user_id: 1, pro_account: true }
}
```