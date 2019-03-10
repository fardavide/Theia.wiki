Cache can be configured in `TheiaConfig`
For clean cache manually, use: `theia.cleanCache( 5.days )`

It will delete all the `File`s with extension `CACHE_EXT` with `File.lastModified` older than `olderThan` from `TheiaConfig.defaultCacheDirectory`

`olderThan` is `Duration` for query files to delete. 

Default is `0.mins` so all the caches will be deleted.