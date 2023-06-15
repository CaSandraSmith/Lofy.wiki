~~~~
store = {
  session: {
    user: {
      userData
    }
  },
  playlists: {
    allPlaylists: {
      [playlistId]: {
        playlistData,
        Owner: {
          ownerData,
        },
      }
    },
    singlePlaylist: {
      playlistData,
      songs: [songData],
      Owner: {
        ownerData,
      },
    },
    currentUserPlaylists: {
      playlistData
    },
  }
};
~~~~