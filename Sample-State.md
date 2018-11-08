# Sample State

```javascript
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Sunday Morning",
        artistId: 1,
        albumId: 1
      },
      2: {
        id: 2,
        title: "I'm Not the Only One"
        artistId: 2,
        albumId: 2
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Songs About Jane",
        artistId: 1,
        year: 2002
      },
      2: {
        id: 2,
        title: "In the Lonely Hour",
        artistId: 2,
        year: 2014
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Maroon 5"
      },
      2: {
        id: 2,
        name: "Sam Smith"
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "My Favorite Songs",
        authorId: 1,
        followerIds: []
      },
      2: {
        id: 2,
        title: "Slow",
        authorId: 2,
        followerIds: []
      }
    },
    users: {
      1: {
        id: 1,
        name: "Michael Ko",
        username: "mk872",
        authoredPlaylistsIds: [1],
        followedPlaylistsIds: [2]
      },
      2: {
        id: 2,
        name: "John Smith",
        username: "johnsmith123",
        authoredPlaylistsIds: [2],
        followedPlaylistsIds: []
      }
    }
  },
  ui: {
    loading: true/false,
    song playing: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    currentUserId: 25
  }
}

```