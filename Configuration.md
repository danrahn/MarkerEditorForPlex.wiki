# Configuring Plex Intro Editor

The intro editor's settings are saved to `config.json` alongside the main program. An example configuration can be found in [`config.example.json`](https://github.com/danrahn/PlexIntroEditor/blob/main/config.example.json). All fields have default values as outlined below, so a minimal `config.json` could simple be the empty `{}`:

```json
{
    "dataPath" : "/optional/path/to/data/directory",
    "database" : "/optional/path/to/com.plexapp.plugins.library.db",
    "host" : "localhost",
    "port" : 3232,
    "logLevel" : "DarkInfo",
    "features" : {
        "autoOpen" : true,
        "extendedMarkerStats" : true,
        "backupActions" : true,
        "previewThumbnails" : true,
        "pureMode" : false
    }
}
```

## First Run

While you can create config.json yourself, the first time the application runs it should detect that config.json is missing and ask if you want to interactively configure Plex Intro Editor.

<details>
<summary>Click to view example output</summary>

```
Welcome to Plex Intro Editor! It looks like this is your first run, as config.json
could not be found. Would you like to go through the first-time setup [y/n]? (default: y): y

During this initial setup, you'll be asked a series of configuration questions. If a default
is available, it will be provided in parentheses, and pressing 'Enter' will select that value.

If you are asked to provide a path, provide it without quotes or other escaped characters.

For more information about what these settings control, see https://github.com/danrahn/PlexIntroEditor/wiki/Configuration

Press Enter to continue to configuration (Ctrl+C to cancel at any point):

Plex data directory path (default: auto): P:\Plex\Plex Media Server
Plex database path (default: auto):
Plex Intro Editor host (default: localhost): 192.168.1.2
Plex Intro Editor port (default: 3232):
Server log level (see wiki for available values) (default: Info): DarkVerbose
Do you want the app to open in the browser automatically [y/n]? (default: y): n
Do you want to display extended marker statistics [y/n]? (default: y):
Do you want to track/backup custom marker actions [y/n]? (default: y):
Do you want to view preview thumbnails when editing markers [y/n]? (default: y):
Do you want to enable pureMode (see wiki) [y/n]? (default: n):
```

</details>

## Main Settings

If you don't go through the first-run steps, or want to tweak your configuration after the fact, open (or create) `config.json` in a text editor, and set the following fields if different from the default:

### `dataPath`

This is the full path to the Plex [data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/). This is only necessary if the application can't find the data directory automatically. It's also optional if `previewThumbnails` are disabled. Note that for Windows paths, backslashes (`\`) must be escaped, e.g. `"C:\\Path\\To\\Plex Media Server"`.

---

### `database`

The full path to the Plex database, which will be `com.plexapp.plugins.library.db` within the `Plug-in Support/Databases` folder, within the Plex data directory. Optional if `dataPath` is supplied, or `dataPath` is found automatically by the application. Providing an explicit path can be useful for testing if you want to run this application on a copy of your database before running it against the real thing.

---

### `host`

The hostname Node will listen on. Defaults to `localhost`, but could be changed to e.g. the machine's LAN IP if you want to modify markers on a different device on your local network. Note that this application has no authentication/safeguards, so be careful about how widely you expose the application.

---

### `port`

The port the server will listen on. Defaults to 3232.

---

### `logLevel`

Determines the level of logging to the console, both server- and client-side. Valid values are `TMI`, `Verbose`, `Info`, `Warn`, and `Error`, with a default of `Info` (i.e. show only `Info` and higher messages). Output is color-coded for consoles that support it, so `Dark` can be prefixed to any log level option to force a dark themed color scheme if it can't be detected automatically (e.g. `DarkVerbose`).

---

### `features`

A dictionary of toggleable settings, as outlined [below](#feature-settings).

---

## Feature Settings

### `autoOpen`

If `true`, automatically opens the application in your default browser after startup. If not provided, defaults to `true`.

---

### `extendedMarkerStats`

Gathers statistics about all markers in the database on startup to compile per library/show/season marker data. It's recommended to keep this enabled, but can increase boot time and memory footprint with large libraries.

---

### `backupActions`

Writes all marker actions to a separate database to allow for restoring previous edits that Plex destroyed. Defaults to `true`, and should only be disabled if the application runs into issues with it enabled. If disabled, any markers that Plex decides to discard (e.g. after adding a new episode to a season with custom markers) will be lost forever.

---

### `previewThumbnails`

Determines whether to attempt to grab [video preview thumbnails](https://support.plex.tv/articles/202197528-video-preview-thumbnails/) when adding/editing markers to give a visual guide of where you are in a video. Defaults to `true`, but can be disabled if your libraries don't have preview thumbnails enabled, or you don't find them useful. Its usefulness also decreases if you've increased [`GenerateBIFFrameInterval`](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/), or if your videos have a high keyframe interval and `GenerateBIFKeyframesOnly` is set to the default of `true`, as the gap between thumbnails widens making it harder to pinpoint a specific point in time completely within the editor.

---

### `pureMode`

By default, when markers are manually added or edited, a currently unused column of the marker's database entry is filled with some auxiliary information  that allows the editor to show some useful information when viewing markers (date modified, and whether a marker was originally generated by Plex or the user). Defaults to `false`, but if you want to keep your database as clean as possible at the cost of some minor reduced functionality, set it to `true`.

---

## Docker

Configuration is slightly different in Docker. Instead of `config.json`, three values are instead provided in the `docker run` command:

```bash
docker run -p 3233:3232 \
           -v /path/to/config:/Data \
           -v /path/to/PlexData:/PlexDataDirectory \
           -it danrahn/plex-intro-editor:latest
```

* `-p port:3232`, where `port` is the external port used to access the web app (_not_ 3232). Overrides config.json's [`port`](#port).
* `-v /path/to/config:/Data`, where `/path/to/config` is the local directory you want to use to store your configuration and [backup database](#backupactions).
* `-v /path/to/PlexData:/PlexDataDirectory`, where `/path/to/PlexData` is the path to the [Plex Data Directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/). Overrides both [`dataPath`](#datapath) and [`database`](#database) in config.json.
* config.json's [`host`](#host) is ignored, overridden with `0.0.0.0`.

## Examples

### Minimal

Let the application figure out where the Plex data directory/database is, and use the defaults outlined above. The application will print an error message to the console and fail to start if it isn't able to automatically determine the data path's location.

```json
{}
```

### Custom database

If you don't want to run this application on your Plex database directly, but still want to make use of preview thumbnails, you can specify a custom database path:

```json
{
    "database" : "C:\\Test\\com.plexapp.plugins.library.db",
    "features" : {
        "previewThumbnails" : true
}
```

### Various Adjustments

The following example
* Sets a custom Plex data path
* Uses the machine's LAN IP address to allow other devices on the local network to access the web application
* Logs as much information as possible to the console ("Too Much Information")
* Disables auto-open on boot
* Disables preview thumbnails
* Enables "pure" mode

```json
{
    "dataPath" : "P:\\Plex\\Plex Media Server",
    "host" : "192.168.0.10",
    "logLevel" : "TMI",
    "features" : {
        "autoOpen" : false,
        "previewThumbnails" : false,
        "pureMode" : true
    }
}
```