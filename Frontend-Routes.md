# Frontend Routes

* `Root`
  * `App`
    * `SideNavBar`
    * (main component goes here)
    * `MusicPlayer`

The following routes, defined in `App`, will render components between `SideNavBar` and `MusicPlayer`.

### `general`
* `/`
  * `Splash` (Front Page)
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

### `browse pages` (feed page)
* `/browse`
  * `BrowseNavBar`
* `/browse/playlists`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
  * Default page when logged in.
* `/browse/songs`
  * `SongIndex`
    * `SongIndexItem`
* `/browse/albums`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/browse/artists`
  * `ArtistIndex`
    * `ArtistIndexItem`

### `search`
* `/search`
  * `SearchBar`
* `/search/results/:input`
  * `SearchNavBar`
  * `SongIndex`
    * `SongIndexItem`
  * `AlbumIndex`
    * `AlbumItemIndex`
  * `PlaylistIndex`
    * `PlaylistItemIndex`
  * `ArtistIndex`
    * `ArtistIndexItem`
* `search/artists/:input`
  * `SearchNavBar`
  * `ArtistIndex`
  * `ArtistIndexItem`
* `search/albums/:input`
  * `SearchNavBar`
  * `AlbumIndex`
  * `AlbumIndexItem`
* `search/songs/:input`
  * `SearchNavBar`
  * `SongIndex`
  * `SongIndexItem`
* `search/playlists/:input`
  * `SearchNavBar`
  * `PlaylistIndex`
  * `PlaylistIndexItem`

### `show pages`
* `/users/:userId`
  * `UserProfile`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/playlists/:playlistId`
  * `PlaylistProfile`
  * `SongIndex`
    * `SongIndexItem`
* `/albums/:albumId`
  * `AlbumProfile`
  * `SongIndex`
    * `SongIndexItem`
* `/artists/:artistId`
  * `ArtistProfile`
  * `SongIndex`
    * `SongIndexItem`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/artists/:artistId/about`
  * `ArtistBio`

### `collection pages` (library)
All collection routes will render `CollectionNavBar` (links to playlists, songs, etc.)
* `/collection/playlists`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/collection/songs`
  * `SongIndex`
    * `SongIndexItem`
* `/collection/artists`
  * `ArtistIndex`
    * `ArtistIndexItem`
* `/collection/albums`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/collection/playlists/new`
  * `PlaylistForm`

