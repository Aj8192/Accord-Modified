# Library category navigation fix

Fixed the Playlists, Artists, and Albums shortcuts in the Library screen.

- Added `LibraryCategorySubFragment`, a Library-owned category list screen.
- Connected Playlists to `PlaylistAdapter` and the existing playlist detail flow.
- Connected Artists to `ArtistAdapter` and the existing artist detail flow.
- Connected Albums to `AlbumAdapter` and the existing album detail flow.
- Kept the category screens in the Library wrapper's back stack, so the toolbar/back navigation returns to Library.

Build verification: not completed in this environment because Gradle 8.13 is not cached and the environment cannot reach `services.gradle.org` to download it.
