{
  entities: {
    albums: {
      1: {
        id: 1,
        name: "Rockin' Times",
        artistId: 5,
        releaseDate: "April 7th, 2016"
        albumArtUrl: "...url"
      },
      7: {
        id: 7,
        name: "Hard Luck",
        artistId: 5,
        releaseDate: "February 15th, 2017"
        albumArtUrl: "...url"
      },
      9: {
        id: 9,
        name: "Keep on Rockin'",
        artistId: 5,
        releaseDate: "February 15th, 2016"
        albumArtUrl: "...url"
      }
    },
   tracks: {
      6: {
        id: 6,
        title: "Rock Hard",
        albumId: 9,
        ord: 1
      },
      7: {
        id: 7,
        title: "Rock the Best",
        albumId: 9,
        ord: 2
      },
      8: {
        id: 8,
        title: "Rock Nicely",
        albumId: 9,
        ord: 3
      }
    },
    users: {
      12: {
        id: 12,
        username: "rockFan9384",
        email: "rockin@hotmail.com
        artistImgUrl: "...url"
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}