# Rockbox music folders by Navidrome library

For one Subsonic connector serving several Navidrome libraries, enable native API enrichment and refresh the library snapshot. Use the SyncMusic connector ID as the outer key and Navidrome library IDs as the inner keys in the Rockbox device settings. Example fragment for connector `server`:

```json
{
  "music_routes": {
    "server": {
      "1": "Music/{album_artist}/{year} - {album}/{disc:02}{track:02} - {title}",
      "2": "Sets/{artist}/{title}"
    }
  }
}
```

Each value is a full path template without an extension. Include a disc number to distinguish multidisc tracks. Use explicit templates rather than `{library_path}`. The mapping applies to music only. Other connectors and media kinds retain their usual layouts.

Selection remains separate. Exclude unwanted libraries in the selection rules before planning. Missing or unknown library IDs on selected tracks from a mapped connector block planning. Check the native API and rescan before retrying. Changing a destination can replace existing files. Review the plan before applying.
