# Troubleshooting

If your problem isn't listed here, set the [log level](configuration#log-level) to `Verbose`, reproduce it, and [open an issue](https://github.com/danrahn/MarkerEditorForPlex/issues) with the console output. If the server crashed, also check the `Logs` folder next to Marker Editor for a `MarkerEditor.<date>.err` file.

## Startup

### "File exists, but it doesn't look like the Plex database"

Marker Editor found a file at the database path, but it isn't a Plex library database it can use. Check that:

* Plex has created at least one marker (intro, credits, or ad) on your server. Plex only creates the database entry Marker Editor relies on once it has analyzed something, so a server that has never detected markers won't work yet. Run intro or credits detection on at least one item in Plex first.
* The path points to `com.plexapp.plugins.library.db` in `Plug-in Support/Databases` inside the Plex [data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/).
* In Docker, you mounted the Plex _data_ directory, not the folder Plex is installed in. The install folder also has a `com.plexapp.plugins.library.db` (in `Resources`), but it's an empty template. See [Docker](docker#docker-run).

### Marker Editor opens to Server Settings instead of the editor

If the database path or the data path is invalid, Marker Editor opens in a settings-only mode, with the problem highlighted. The data path is only needed to find the database (if the database path isn't set) and for Plex-generated preview thumbnails, so if you don't need those, you can also turn off preview thumbnails or switch to FFmpeg thumbnails instead. See [Data Path](configuration#data-path).

### The port is already in use, or access is denied

If another program is already using port 3232, change [`port`](configuration#listen-port) in `config.json`. On first run, Marker Editor falls back to [command-line setup](configuration#cli-fallback) if the default port is taken.

On Windows, ports can also be reserved by Hyper-V/WSL, which shows up as an `EACCES` error even though nothing is using the port. Either choose a different port, or restart the Windows NAT service from an elevated command prompt (`net stop winnat`, then `net start winnat`).

### macOS won't open MarkerEditor, or Terminal prints "Killed: 9"

Run `./start.command` instead, which clears the download quarantine and then starts Marker Editor. If macOS still refuses, open System Settings > Privacy & Security and click "Open Anyway". See [Installation](installation#macos).

### Linux: "Permission denied"

Your archive tool didn't keep the files' permissions. Run `chmod +x ./MarkerEditor ./start.sh` in the Marker Editor folder. See [Installation](installation#linux).

### HTTPS isn't working

If the certificate can't be found or loaded, Marker Editor keeps running over HTTP, and Server Settings explain what's wrong with it. A PFX certificate also needs a passphrase. If [`sslOnly`](configuration#force-https) is enabled, Marker Editor exits with an error instead, since there's no HTTP server to fall back to. See [HTTPS Settings](configuration#https-settings).

## Signing In

### I forgot my password

Stop Marker Editor, delete `auth.db` from the `Backup` folder (`/Data/Backup` in Docker), and start it again. You'll be asked to set up a new username and password. Your markers and marker backups aren't affected.

## Thumbnails

### Preview thumbnails don't show up

* **Plex-generated thumbnails** (the default) need a valid [data path](configuration#data-path), and only exist for libraries where Plex's video preview thumbnails are enabled and have been generated.
* **FFmpeg thumbnails** need `ffmpeg` on the path (it's included in the Docker image), and access to the media files themselves at the paths in Plex's database. If Marker Editor runs on a different machine or in Docker, mount the media and add [path mappings](configuration#path-mappings). See [Docker](docker#ffmpeg-thumbnails).
* Also check that "Enable Thumbnail Previews" is on in the client [settings](usage#enable-thumbnail-previews).

## Markers

### My changes were reset

Some Plex actions (reanalyzing a season or movie, or adding an episode to a season) reset that item's markers. Marker Editor detects this, and lets you restore your changes. See [Purged/Re-Added Markers](usage#purgedre-added-markers).
