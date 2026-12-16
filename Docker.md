# Running Marker Editor in Docker

> ⚠️ Marker Editor writes directly to Plex's database. Back up your database before making any changes, and stop Plex Media Server while editing (or use [Detached Mode](detached-mode)).

The image is published as [`danrahn/intro-editor-for-plex`](https://hub.docker.com/r/danrahn/intro-editor-for-plex) (Marker Editor's original name was "Intro Editor for Plex"). Use the `latest` tag for the latest stable release, or `beta` for prereleases.

## Docker Run

```bash
docker run -p 3232:3232 \
           -v /path/to/config:/Data \
           -v /path/to/PlexData:/PlexDataDirectory \
           -it danrahn/intro-editor-for-plex:latest
```

Option|Description
---|---
`-p 3232:3232`|Makes the app available on port 3232 of the host. To use a different port, change the _left_ number, e.g. `-p 8080:3232` for `http://<host>:8080`.
`-v /path/to/config:/Data`|**Required.** Where Marker Editor stores its own data: `config.json`, the marker backup database (`Backup`), and `auth.db` if [authentication](configuration#authentication-settings) is enabled. Any empty directory works.
`-v /path/to/PlexData:/PlexDataDirectory`|**Required.** The Plex Media Server [data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/), i.e. the folder that contains `Plug-in Support`, `Media`, `Metadata`, etc. Must be writable, since markers are written directly to Plex's database.

Common locations of the Plex data directory:

* Linux: `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server`
* Plex in Docker: `<Plex config volume>/Library/Application Support/Plex Media Server`
* Windows: `%LOCALAPPDATA%\Plex Media Server`
* macOS: `~/Library/Application Support/Plex Media Server`

> **Note**: Make sure you mount the _data_ directory, not the folder Plex is installed in. Plex's install folder also contains a `com.plexapp.plugins.library.db` (in `Resources`), but it's an empty template, not your library.

## Docker Compose

The repository includes an example [`docker-compose.yml`](https://github.com/danrahn/MarkerEditorForPlex/blob/main/docker-compose.yml) with the same volumes, plus commented-out examples for mounting media (including from an SMB/CIFS share) for FFmpeg thumbnails. Copy it, adjust the host-side paths, and run:

```bash
docker compose up -d
```

## First Run

On first launch, open `http://<host>:3232` in a browser to go through the [first-run setup](configuration#first-run). The data path and database path are always `/PlexDataDirectory`, so they can't be changed there.

You can also create `/Data/config.json` ahead of time (see [Config.json](configuration#configjson)). Note that `config.json` goes in the `/Data` volume, not in the app's own folder inside the container.

## Configuration Differences

Most settings work the same as outside Docker, but:

* [`dataPath`](configuration#data-path) and [`database`](configuration#database-file) are always `/PlexDataDirectory`.
* [`host`](configuration#listen-host) defaults to `0.0.0.0`. Don't set it to `localhost`, or the app won't be reachable from outside the container.
* [`port`](configuration#listen-port) is the port _inside_ the container, and must match the right side of `-p`. Leave it at 3232, and change the left side of `-p` instead.
* Turn off [`autoOpen`](configuration#open-browser-on-launch), since there's no browser in the container to open (it only logs a warning).
* If you enable [HTTPS](configuration#https-settings), also publish [`sslPort`](configuration#https-port), e.g. `-p 3233:3233`.

## FFmpeg Thumbnails

By default, preview thumbnails come from the thumbnails Plex generated, which only needs the Plex data directory. For more precise thumbnails, Marker Editor can generate them with [FFmpeg](configuration#use-ffmpeg-for-thumbnails), which is included in the image. That needs access to the media files themselves:

1. Mount your media into the container (read-only is fine), e.g. `-v /path/to/media:/media:ro`.
2. If the paths Plex uses for your files don't match where they're mounted in the container, add [path mappings](configuration#path-mappings) in Server Settings (or `pathMappings` in `/Data/config.json`). For example, if Plex sees a file at `D:\TV\Show\S01E01.mkv` (Plex on Windows) or `/data/tv/Show/S01E01.mkv` (Plex in Docker), and that directory is mounted at `/media/tv`:

    ```json
    "pathMappings": [ { "from": "D:\\TV", "to": "/media/tv" } ]
    ```

    ```json
    "pathMappings": [ { "from": "/data/tv", "to": "/media/tv" } ]
    ```

3. Turn on "Use FFmpeg for Thumbnails" in Server Settings.

## Updating

Pull the new image and recreate the container. Your configuration and backups are in the `/Data` volume, so they're kept.

```bash
docker pull danrahn/intro-editor-for-plex:latest
docker stop <container> && docker rm <container>
# Then run the same "docker run" command as before.
```

With Docker Compose:

```bash
docker compose pull
docker compose up -d
```
