This is a list of possible performance optimizations

- Move computationally expensive code to to `main process` and communicate to `renderer process` through ipc
 - [ ] Video decoding
 - [ ] Torrent clients
- Renderer Perf Optimizations
 - [ ] Destroy/GC DOM elements that are no longer in viewport
 - [ ] Use Webpack to target Preact, instead of React, in production

