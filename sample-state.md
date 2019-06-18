{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Los mosquitos",
        albumId: 5,
      },
      2: {
        id: 2,
        title: "Pez Volador",
        albumId: 5,
      },
      3: {
        id: 3,
        title: "Red Beans and Rice",
        albumId: 15,
      }
    },
    albums: {
      1: {
        id: 1,
        name: "Luzia",
        artistId: 5,
      },
      2: {
        id: 2,
        name: "Home",
        artistId: 15,
      }
    },
    artists: {
      1: {
        id: 3,
        name: "Spearhead",
        artistId: 5,
      },
      2: {
        id: 2,
        title: "Cirque du Soleil",
        artistId: 13,
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "Los mosquitos",
        albumId: 5,
      },
      2: {
        id: 2,
        title: "Pez Volador",
        albumId: 5,
      },
      3: {
        id: 3,
        title: "Red Beans and Rice",
        albumId: 15,
      }
    },
    songlists: {
      1: {
        id: 1,
        title: "Los mosquitos",
        albumId: 5,
      },
      2: {
        id: 2,
        title: "Pez Volador",
        albumId: 5,
      },
      3: {
        id: 3,
        title: "Red Beans and Rice",
        albumId: 15,
      }
    },
    users: {
      11: {
        id: 11,
        username: "mintBerry",
        ownedPlaylists: [2, 5],        
      },
      75: {
        id: 75,
        username: "tomIsPetty",
        ownedPlaylists: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    follows: {
      11: {
        id: 11,
        username: "mintBerry",
        ownedPlaylists: [2, 5],        
      },
      75: {
        id: 75,
        username: "tomIsPetty",
        ownedPlaylists: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    friends: {
      11: {
        id: 11,
        username: "mintBerry",
        ownedPlaylists: [2, 5],        
      },
      75: {
        id: 75,
        username: "tomIsPetty",
        ownedPlaylists: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    chirpLikes: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Song title cannot be blank"],
  },
  session: { currentUserId: 1 }
}