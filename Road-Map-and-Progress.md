## **Release 1.2.0**: Movie tracking/recommendations
- [ ] Feature: Movie download progress tracking
- [ ] API: `sort by`, `filter` methods

## **Release 1.1.0**: Personalization, Improved Metadata Support
 - [x] Feature: Show tracking: recently watched

## **Release 1.0.0**: Stability and performance improvements
 - [x] Fix: Show torrent providers, `seasons_complete` method
 - [x] UI: Favorites, Watch List, Recently Watched

## **Release 0.0.8**: Infrastructure and Stability
 - [x] Major infrastructural and stability enhancements

## **Release 0.0.7-alpha**: Personalization, Improved Metadata Support
 - [x] Feature: Shortcut support
 - [x] Feature: UI Improvements

## **Release 0.0.6-alpha**: UI Redesign/MVP
 - [x] **API: Add `themoviedb` MetadataProvider**
 - [x] **Dev: Migrate to Container/Presentational components architecture.**
 - [x] Feature: Save preferences/App State to `~/.popcorn-time-desktop/{config, cache}.json`
 - [x] Perf: Infinite scrolling performance improvements

## **Release 0.0.5-alpha**: Improve Playback and Dev Tooling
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

## **Release 0.0.4-alpha**: Improve torrent speed
 - [x] API: Set a timeout for `TorrentProvider`'s, should fail and return  if they exceed the timeout
 - [x] API: Get status of all `Providers` to notify users of endpoint downtime
 - [x] Dev: Screenshot testing
 - [x] Feature: Query Season torrents and play individual episodes for increased torrent seeders **(HUGE seeder count win)**
 - [x] Metadata and Torrent API caching for faster responses
 - [x] Feature: Get network speed, download speed, other diagnostic information
 - [x] Feature: Get torrent download speed, progress in percentage and mb
 - [x] Feature: Filter torrents with low seeder count

## **Release 0.0.3-alpha**: Improve Video Playback Stability
 - [x] API: Add concatenated torrent metadata (name, title, etc) as single metadata property, allow for imporved torrent hueristics
 - [x] API: Add season summary to MetadataAdapter
 - [x] Dev: Add support for .mlv and other video formats using WebChimera, macOS, Windows
 - [x] Dev: Add initial electron-builder support
 - [x] Dev: Stabilize WebChimera, provide proper fallback methods, progress and buffering loading bindings
 - [x] Feature: Warn user if seeders count is low

## **Release 0.0.2-alpha**: Standard/MVP Features
 - [x] Feature: Search movies
 - [x] Dev: Add initial tests
 - [x] API: Metadata and torrents for Movies and TV shows
 - [x] API: Use episode title to improve torrent search results and increase seeds count
 - [x] UI: TV Show integration

## **Planned features/implementations/migrations**
 - [ ] API: Benchmark torrent download speed
 - [ ] API: Provider 'registration' support, `provides = ['movies', 'shows']`
 - [ ] API: Use remote option. Allow api results to be fetched from api server instead of locally, Isomorphic API server, default to remote server
 - [ ] API: Support for Anime
 - [ ] Dev: Transition to immutability, functional programming paradigms
 - [ ] Dev: Deploy releases through Travis and Appveyor using Artifacts
 - [ ] Feature: Automatic updates with Squirrel
 - [ ] Feature: Build-in VPN
 - [ ] Feature: Keyboard Shortcut support
 - [ ] Feature: Mutli-lang subtitle support
 - [ ] Perf: Compile to preact using webpack alias
 - [ ] Perf: Minimize react re-renders (using `why-did-you-update`)