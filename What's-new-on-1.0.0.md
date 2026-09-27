# What's new

- Replaced ffmpeg.wasm with [Mediabunny](https://mediabunny.dev/) for joining segments into MP4
- Much lower RAM usage: segments are downloaded, processed and written to disk at the same time, so the full video is never kept in memory
- Save directly to disk on Chromium-based desktop browsers (Chrome, Edge, Brave, etc.). Other browsers keep the file in browser storage until you click **Download now**
- Works on more browsers: `SharedArrayBuffer` and cross-origin isolation are no longer required
- Cancel a download while it is in progress
- Progress now shows processed segments and downloaded size
- Failed segments are retried automatically, waiting longer between each attempt
- Clear error messages for encrypted streams and fMP4 (`#EXT-X-MAP`) streams, which are not supported yet
- Rewritten download engine with a class-based design
- Removed the `?url={URL}` parameter. See the [notice in the README](https://github.com/tuhinpal/hls-downloader#notice-to-all-piracy-sites) for why

## Known limitations

- Encrypted (AES-128) and fMP4 HLS streams are not supported yet
- Streams that change codec partway through are not supported