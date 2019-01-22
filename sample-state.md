# Sample State

```js
{
  entities: {
    albums: {
      1: {
        id: 1,
        name: "Abbey Road",
        releaseDate: "1969-09-26"
        artist: 'The Beatles',
        description: "Abbey Road is the eleventh studio album by English rock band the Beatles, released on 26 September 1969 by Apple Records. The recording sessions for the album were the last in which all four Beatles participated.",
        upcEan: "YEX.749",
        catalogNumber: "PCS7088",
        imgUrl: "./assets/img/albums/album_1.jpg",
        publishedState: true,
        genreIds: [1],
        trackIds: [1, 2, 3, 4, 5, 6, 7],
        followIds: [6, 76, 444, 342]
      },
      2: {
        id: 2,
        name: "Dark Matter",
        releaseDate: "2016-12-09"
        artist: 'Tree River',
        description: "Produced and mixed by Greg Dunn...",
        upcEan: "",
        catalogNumber: "",
        imgUrl: "./assets/img/albums/album_2.jpg",
        publishedState: true,
        genreIds: [10, 17, 67, 69],
        trackIds: [14, 15, 16],
        followIds: [255, 277, 998],
        bonusTracks: [17, 18]
      }
    },
    tracks: {
      25: {
        id: 25,
        albumId: 3,
        name: "Echo Park",
        duration: "02:37",
        lyrics: "Well the sun set down in Echo Park...",
        releaseDate: "",
        genreIds: [10, 17, 67]
      },
      26: {
        id: 26,
        albumId: 3,
        name: "Mountains",
        duration: "04:02",
        lyrics: "In mountains, I find the ancient piece of mind...",
        releaseDate: "",
        genreIds: [10, 17, 67]
      },
      27: {
        id: 27,
        albumId: 3,
        name: "I Am",
        duration: "03:58",
        lyrics: "I am my hands...",
        releaseDate: "",
        genreIds: [10, 17, 67]
      },
    },
    genres: {
      1: {
        id: 1,
        name: "rock",
        albumIds: [1]
      },
      10: {
        id: 10,
        name: "alternative",
        albumIds: [2, 3],
        trackIds: [25, 26, 27]
      },
      17: {
        id: 17,
        name: "indie folk rock",
        albumIds: [2, 3],
        trackIds: [25, 26, 27]
      },
      67: {
        id: 67,
        name: "brooklyn",
        albumIds: [2, 3],
        trackIds: [25, 26, 27]
      },
      69: {
        id: 69,
        name: "emo",
        albumIds: [2, 3],
        track_Ids: [25, 26, 27]
      },
    }
    users: {
      1: {
        id: 1,
        username: "jtdespinosa",
        albumIds: [2, 3],
        trackIds: [25, 26, 27],
        followIds: [567, 589, 998]        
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