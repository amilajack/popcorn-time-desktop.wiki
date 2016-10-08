##**Release 0.0.6-alpha**: UI Redesign/MVP
 - [ ] API: `sort by`, `filter` methods
 - [ ] API: Add `themoviedb` MetadataProvider
 - [ ] Dev: Migrate to Container/Presentational components architecture.
 - [ ] Dev: Deploy releases through Travis and Appveyor using Artifacts
 - [ ] Feature: Save preferences/App State to `~/.popcorn-time-desktop/{config, cache}.json`
 - [ ] Feature: Show tracking: history, recently added, recommended, favorites, follow tv shows, playback percentage
 - [ ] Feature: Alert when new update available.
 - [ ] Feature: Movie download progress tracking
 - [ ] Perf: Minimize react re-renders (using `why-did-you-update`)
 - [ ] Perf: Infinite scrolling performance improvements
 - [ ] UI: Add designs for 'Movie Playing' and 'Movie List', 'Movie Page' states
 - [ ] UI: Favorites, Watch List, Recently Watched sections
 - [ ] UI: Styling, implementation of mockup UI's

##**Release 0.0.5-alpha**: Improve Playback and Dev Tooling
 - [x] API: CC support (opensubtitles, etc), SubtitleAdapter
 - [x] API: Favorites, Watch List, Recently Watched
 - [x] Dev: Drop Webchimera support, migrate to native
 - [x] Dev: Add initial Flow support
 - [x] Dev: Add initial Redux support
 - [x] Feature: Embedded subtitle support, **behind flag**
 - [x] Feature: Support external playback methods, **behind flag**
 - [x] Feature: Downloaded content persistence
 - [x] Feature: Custom endpoint configuration
 - [x] Feature: Half-star ratings

##**Release 0.0.4-alpha**: Improve torrent speed
 - [x] API: Set a timeout for `TorrentProvider`'s, should fail and return  if they exceed the timeout
 - [x] API: Get status of all `Providers` to notify users of endpoint downtime
 - [x] Dev: Screenshot testing
 - [x] Feature: Query Season torrents and play individual episodes for increased torrent seeders **(HUGE seeder count win)**
 - [x] Metadata and Torrent API caching for faster responses
 - [x] Feature: Get network speed, download speed, other diagnostic information
 - [x] Feature: Get torrent download speed, progress in percentage and mb
 - [x] Feature: Filter torrents with low seeder count

##**Release 0.0.3-alpha**: Improve Video Playback Stability
 - [x] API: Add concatenated torrent metadata (name, title, etc) as single metadata property, allow for imporved torrent hueristics
 - [x] API: Add season summary to MetadataAdapter
 - [x] Dev: Add support for .mlv and other video formats using WebChimera, macOS, Windows
 - [x] Dev: Add initial electron-builder support
 - [x] Dev: Stabilize WebChimera, provide proper fallback methods, progress and buffering loading bindings
 - [x] Feature: Warn user if seeders count is low

##**Release 0.0.2-alpha**: Standard/MVP Features
 - [x] Feature: Search movies
 - [x] Dev: Add initial tests
 - [x] API: Metadata and torrents for Movies and TV shows
 - [x] API: Use episode title to improve torrent search results and increase seeds count
 - [x] UI: TV Show integration

## Future releases
* **Release 0.0.7-alpha**: Refactoring, Performance Improvements

##**Planned features/implementations/migrations**
 - [ ] API: Benchmark torrent download speed
 - [ ] API: Provider 'registration' support, `provides = ['movies', 'shows']`
 - [ ] API: Use remote option. Allow api results to be fetched from api server instead of locally, Isomorphic API server, default to remote server
 - [ ] API: Support for Anime
 - [ ] Dev: Transition to immutability, functional programming paradigms
 - [ ] Dev: Migrate to Webpack 2
 - [ ] Dev: Parallelize mocha tests
 - [ ] Dev: Drop dependency for `babel-preset-es2015`, restrict to node 6+
 - [ ] Dev: Improve build times using `gulp newer/gulp changed` build method
 - [ ] Feature: Automatic updates with Squirrel
 - [ ] Feature: Build-in VPN
 - [ ] Feature: Keyboard Shortcut support
 - [ ] Feature: Mutli-lang subtitle support
 - [ ] Feature: Application icon shortcuts on installation
 - [ ] Perf: Compile to preact using webpack alias