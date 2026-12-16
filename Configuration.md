# Configuring Marker Editor

## First Run

The first time you use Marker Editor, the application should automatically launch a browser tab, taking you to the server settings dialog:

<details>
<summary>First run configuration dialog</summary>

![Client-side server configuration](https://github.com/user-attachments/assets/97fb2e5e-61e2-4d80-8c5e-c38f162d085f)

</details>

&nbsp;

You can hover over the question mark icon to get more information about what each specific setting controls, or see the [descriptions below](#main-settings).

Edit the settings as necessary (in many cases, the default values will be enough to get started with Marker Editor), and click "Apply". If all values are valid, you should see a "Settings applied" message, and clicking reload or refreshing the page should take you to the editor.

If you are not able to access a browser on the machine running Marker Editor, you have a couple options:

* Start Marker Editor with `--cli-setup`. This will force Marker Editor to enter the command-line setup mode. See [CLI Fallback](#cli-fallback).
* Manually create `config.json` in the root directory of this application. See [Config.json](#configjson).

---

### CLI Fallback

If you cannot access the default host:port (`http://localhost:3232`), or prefer CLI setup, you can instead use the CLI setup wizard. To do this, start the application with `--cli-setup` (e.g. `node app.js --cli-setup` if running from source, `./MarkerEditor --cli-setup` on macOS and Linux, or `.\MarkerEditor.exe --cli-setup` on Windows). The wizard also starts automatically on first run if something else is already using `localhost:3232`.

<details>
<summary>Click to view example --cli-setup output</summary>

```
Welcome to Marker Editor for Plex! It looks like this is your first run, as config.json
could not be found. Would you like to go through the first-time setup [y/n]? (default: y):

During this initial setup, you'll be asked a series of configuration questions. If a default
is available, it will be provided in parentheses, and pressing 'Enter' will select that value.

If you are asked to provide a path, provide it without quotes or other escaped characters.

NOTE: the user account running this program must have read access to the database to view
      markers, and write access to add, edit, or delete markers.

For more information about what these settings control, see https://github.com/danrahn/MarkerEditorForPlex/wiki/Configuration

Press Enter to continue to configuration (Ctrl+C to cancel at any point):

Plex data directory path (default: auto, -1 to skip): P:\Plex\Plex Media Server
Plex database file (full path) (default: auto, -1 to skip):
Editor host (default: localhost): 192.168.1.2
Editor port (default: 3232):
Server log level (see wiki for available values) (default: Info): DarkVerbose
Do you want to enable secure (HTTPS) connections (note
that this requires a valid PFX or PEM certificate) [y/n]? (default: n):
Do you want to require a username/password to access this application [y/n]? (default: n): y
Session timeout (default: 86400): 
Username: MyCoolUsername
Password: **********
Confirm password: **********
Do you want the app to open in the browser automatically [y/n]? (default: y): n
Do you want to display extended marker statistics [y/n]? (default: y):
Do you want to view preview thumbnails when editing markers [y/n]? (default: y):

Preview thumbnails can use either Plex's generated thumbnails or generate them
on-the-fly with ffmpeg. While Plex's thumbnails can be retrieved much faster
and use fewer resources, they are far less accurate, and are not available if
they are disabled in your library.
Do you want to use Plex's generated thumbnails (y), or ffmpeg (n) [y/n]? (default: y): n

Path Mappings:
If you're running Marker Editor and Plex Media Server on different devices, file paths
may be different between this machine and what's in Plex's database. If so, FFmpeg
generated thumbnails won't work. However, you can specify path mappings below to replace
path prefixes (e.g. replace 'Z:\Media\Movies' with '/mnt/Media/Movies').

NOTE: Path mappings are case-sensitive.

Do you want to add a path mapping [y/n]? (default: n): y
Map from: /mnt/data
Map to: Z:\
WARN: 'from' path does not end with a path separator, but
      'to' path does. Is that intentional?
Confirm mapping from '/mnt/data' to 'Z:\' [y/n]? (default: y):
Mapping added!
Do you want to add another path mapping [y/n]? (default: n):
```

</details>

---

### Command-Line Options

Marker Editor accepts the following options (shown here for a pre-built package on macOS or Linux; use `.\MarkerEditor.exe` on Windows, or `node app.js` when running from source):

Option|Description
---|---
`-v`, `--version`|Print the current version and exit.
`-h`, `--help`|Print the available options and exit.
`--cli-setup`|Set up Marker Editor in the terminal instead of the browser. See [CLI Fallback](#cli-fallback).
`--config-override <file>`|Use the given config file instead of the standard `config.json`.

---

## Main Settings

If you don't go through the first-run steps, or want to tweak your configuration after the fact, open (or create) `config.json` in a text editor, and set the following fields if different from the default:

### Data Path

`dataPath` in config.json. This is the full path to the Plex [data directory](https://support.plex.tv/articles/202915258-where-is-the-plex-media-server-data-directory-located/). This is only necessary if the application can't find the data directory automatically. It's used to find the database (if [`database`](#database-file) isn't set) and for Plex-generated preview thumbnails, so it's optional if `database` is set and [`previewThumbnails`](#use-preview-thumbnails) are disabled or use [FFmpeg](#use-ffmpeg-for-thumbnails).

If Plex-generated preview thumbnails are enabled and the data path is invalid, Marker Editor starts in a settings-only mode that explains the problem, where you can fix the path, or turn off (or switch) preview thumbnails.

Note that for Windows paths, backslashes (`\`) must be escaped, e.g. `"C:\\Path\\To\\Plex Media Server"`.

---

### Database File

`database` in config.json. The full path to the Plex database. If a folder is provided, the application will look for `com.plexapp.plugins.library.db` within that folder. By default, looks in `Plug-in Support/Databases` within the Plex data directory. Optional if `dataPath` is supplied, or `dataPath` is found automatically by the application. Providing an explicit path can be useful for testing if you want to run this application on a copy of your database before running it against the real thing.

---

### Listen Host

`host` in config.json. The hostname Node will listen on. Defaults to `localhost`, but could be changed to e.g. the machine's LAN IP if you want to modify markers on a different device on your local network. If you do, consider enabling [authentication](#authentication-settings), and be careful about how widely you expose the application.

---

### Listen Port

`port` in config.json. The port the server will listen on. Defaults to 3232. Must be between 1 and 65535 (inclusive). A value greater than 1024 is highly recommended.

---

### Base URL

`baseUrl` in config.json. This is useful for reverse proxies that e.g. forward `http://host:80/markerEdit` to `http://host:3232`. In that example, `baseUrl` should be `/markerEdit/`. Default is `/`.

---

### Log Level

`logLevel` in config.json. Determines the level of logging to the server's console. From most to least verbose, valid values are `Extreme`, `TMI`, `Verbose`, `Info`, `Warn`, `Error`, and `Critical`, with a default of `Info` (i.e. show only `Info` and higher messages). Output is color-coded for consoles that support it, so `Dark` can be prefixed to any log level option to force a dark themed color scheme if it can't be detected automatically (e.g. `DarkVerbose`). `Trace` can also be prefixed (before `Dark`, e.g. `TraceDarkVerbose`) to include a stack trace with every message, which can help when debugging.

The browser console's log level is set separately, in the client [settings dialog](usage#log-level).

Errors that crash the server are also written to a `MarkerEditor.<date>.err` file in the `Logs` folder next to the application, in case the console window closes before you can read them.

---

### HTTPS

`ssl` in config.json. A dictionary of SSL/HTTPS related settings, as outlined [below](#https-settings).

### Authentication

`authentication` in config.json. A dictionary of authentication related settings, as outlined [below](#authentication-settings).

> Note: If enabled, config.json is not used to store the username/password, so adding those fields to config.json will have no effect. Your username and (hashed) password are stored in auth.db, which lives in this application's Backup directory (`/Data/Backup` in Docker). If you forget your password, stop Marker Editor and delete auth.db, and you'll be asked to set up a new username and password the next time you open the app.

### Features

`features` in config.json. A dictionary of toggleable settings, as outlined [below](#feature-settings).

---

### Path Mappings

`pathMappings` in config.json. An array of `"from"`/`"to"` mappings that will be used if [`preciseThumbnails`](#use-ffmpeg-for-thumbnails) are enabled. Mappings are case-sensitive. This is useful if you're running Marker Editor on a different machine than your Plex Server, file paths aren't the same between them, and you still want to use FFMpeg-based thumbnails.

See an example scenario [below](#custom-path-mappings).

## HTTPS Settings

### Enabled

`enabled` in config.json. If `true`, will attempt to start an HTTPS server based on the values below. Defaults to `false`.

### Force HTTPS

`sslOnly` in config.json. If `true`, will only start an HTTPS server, forcing secure connections. Defaults to `false`.

### HTTPS Host

`sslHost` in config.json. The hostname to listen on for HTTPS connections. Defaults to `0.0.0.0`.

### HTTPS Port

`sslPort` in config.json. The port the listen on for HTTPS connections. Defaults to `3233`.

### Certificate Type

`certType` in config.json. Must be either `"pfx"` for PFX certificates, or `"pem"` for PEM-based certificates. Defaults to `"pfx"`, unless it isn't set and only the PEM certificate and key are, in which case `"pem"` is used.

### PFX Path

`pfxPath` in config.json. The full path to a PKCS#12 certificate file. Only used if `certType` is `"pfx"`.

### PFX Passphrase

`pfxPassphrase` in config.json. The password for the PFX certificate file. Only used if `certType` is `"pfx"`, and required: a PFX certificate without a passphrase isn't treated as configured. Server Settings never send the saved passphrase back to the browser, so leaving the field empty there keeps the saved one.

### PEM Certificate

`pemCert` in config.json. The full path to a PEM-formatted certificate file. Only used if `certType` is `"pem"`.

### PEM Key

`pemKey` in config.json. The full path to a PEM-formatted private key file. Only used if `certType` is `"pem"`.

### If the Certificate Doesn't Work

If HTTPS is enabled but the certificate can't be found or loaded, Marker Editor keeps running over plain HTTP. Server Settings explain why HTTPS isn't running, and won't save until the certificate is fixed or HTTPS is turned off. If [`sslOnly`](#force-https) is also enabled, there's no HTTP server to fall back to, so Marker Editor exits with an error instead.

## Authentication Settings

### Enabled

`enabled` in config.json. If `true`, require a username and password to access the application. If not provided, defaults to `false`.

* When you turn authentication on in Server Settings for the first time, you'll be asked to choose a username and password. Usernames can't contain whitespace, and can be at most 256 characters.
* Turning authentication off from Server Settings requires your current password.
* While authentication is on, exports, thumbnails, and every other request require you to be signed in.
* If your configuration is invalid (e.g. after a Plex move), you can still sign in to fix it.

### Session Timeout

`sessionTimeout` in config.json. The number of seconds of inactivity before an authenticated session is destroyed. Must be at least 300 seconds (5 minutes): smaller values are raised to 300. If not provided, defaults to one day (`86400`). Changes apply to existing sessions too.

### Trust Proxy

`trustProxy` in config.json. Only needed if Marker Editor is behind a reverse proxy, and can only be set in config.json. When authentication is enabled, requests from signed-out clients (including sign-in attempts) are rate limited per client IP, and this setting tells Marker Editor which `X-Forwarded-For` headers to trust when determining that IP. It accepts the same values as Express's [`trust proxy`](https://expressjs.com/en/guide/behind-proxies.html) setting:

* `false` (the default): don't trust any proxy. The proxy's own IP is used.
* `true`: trust all proxies (only safe if Marker Editor can't be reached except through the proxy).
* A number: trust that many hops from the front-facing proxy.
* A string of IPs or subnets: trust only those proxies, e.g. `"loopback, 192.168.1.0/24"`.

The special value `"ignore"` skips the proxy check entirely. Use it only if the rate limiter is logging proxy configuration errors you can't otherwise resolve.

## Feature Settings

### Open Browser on Launch

`autoOpen` in config.json. If `true`, automatically opens the application in your default browser after startup. If not provided, defaults to `true`.

---

### Extended Marker Statistics

`extendedMarkerStats` in config.json. Gathers statistics about all markers in the database on startup to compile per library/show/season marker data. It's recommended to keep this enabled, but can increase boot time and memory footprint with large libraries.

---

### Use Preview Thumbnails

`previewThumbnails` in config.json. Determines whether the application should retrieve preview thumbnails when adding/editing markers to give a visual guide of where you are in a video. If enabled (the default), the retrieval method depends on [`preciseThumbnails`](configuration#use-ffmpeg-for-thumbnails) below.

---

### Use FFmpeg for Thumbnails

`preciseThumbnails` in config.json. Determines how to retrieve preview thumbnails if [`previewThumbnails`](configuration#use-preview-thumbnails) is enabled:

* If `false` (the default), attempts to use the [video preview thumbnails](https://support.plex.tv/articles/202197528-video-preview-thumbnails/) that Plex generates to retrieve the thumbnail closest to the current timestamp. This won't work if preview thumbnails are disabled for a library, and its usefulness decreases if you've increased [`GenerateBIFFrameInterval`](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/). It is also less useful if your media has a high keyframe interval and `GenerateBIFKeyframesOnly` is set to the default of `true`, as the gap between thumbnails widens, making it harder to pinpoint a specific point in time within the editor.
* If `true`, uses [`ffmpeg`](https://ffmpeg.org/) to generate thumbnails on-the-fly, with 100ms accuracy. While much more accurate than the option above, it requires `ffmpeg` to be in your path, and can take significantly more time to generate versus the near immediate retrieval of the pre-generated preview thumbnails.

> **Note**: The Docker image includes `ffmpeg`, but the container also needs access to your media files. Mount them into the container, and add [path mappings](#path-mappings) if the paths in the container don't match the ones Plex uses. See [Docker](docker#ffmpeg-thumbnails).

---

### Write Extra Data

> **Experimental**

`writeExtraData` in config.json. If enabled, marker changes are also mirrored into the `extra_data` field of each item's media part, where Plex keeps its own copy of the markers it detected. This isn't necessary for Plex to pick up marker changes, but it does result in a more consistent database. Defaults to `false`.

All marker changes keep `extra_data` in sync: adds, edits, deletes, bulk actions, imports, purged marker restores, and section-wide deletes.

The downside is that it's another point of failure. If Plex changes the format of `extra_data`, writing data in the now-old format could corrupt it. It also requires PMS 1.40 or newer. If your database still uses the older format, this setting is turned off automatically and can't be enabled.

---

### Auto-Suspend

`autoSuspend` in config.json. If `true`, the server automatically [pauses](usage#pause-server) (disconnects from Plex's database) after a period of inactivity, cutting down on the time spent connected to the database. The next request from the browser resumes it. If [authentication](#authentication-settings) is enabled, only signed-in requests can wake a suspended server. Defaults to `false`.

Auto-suspend is turned off while [Detached Mode](detached-mode) is active.

---

### Auto-Suspend Timeout

`autoSuspendTimeout` in config.json. The number of seconds of inactivity before the server is suspended, if [`autoSuspend`](#auto-suspend) is enabled. Must be between 60 and 2147483 seconds. Defaults to `900` (15 minutes). Server Settings also accept values like `1h30m` or `45m`.

---

## Config.json

The editor's settings are saved to `config.json` alongside the main program (in `/Data` when running in [Docker](docker)). While these settings can be configured in the browser or via [`--cli-setup`](#cli-fallback), `config.json` can also be edited directly. An example configuration can be found in [`config.example.json`](https://github.com/danrahn/MarkerEditorForPlex/blob/main/config.example.json). All fields have default values as outlined below, so a minimal `config.json` could simply be the empty `{}`:

```json
{
    "dataPath" : "/optional/path/to/data/directory",
    "database" : "/optional/path/to/com.plexapp.plugins.library.db",
    "host" : "localhost",
    "port" : 3232,
    "baseUrl" : "/",
    "logLevel" : "DarkInfo",
    "ssl" : {
        "enabled" : false,
        "sslOnly" : false,
        "sslHost" : "0.0.0.0",
        "sslPort" : 3233,
        "certType" : "pfx",
        "pfxPath" : "",
        "pfxPassphrase" : "",
        "pemCert" : "",
        "pemKey" : ""
    },
    "authentication" : {
        "enabled" : false,
        "sessionTimeout" : 86400,
        "trustProxy" : false
    },
    "features" : {
        "autoOpen" : true,
        "extendedMarkerStats" : true,
        "previewThumbnails" : true,
        "preciseThumbnails" : false,
        "writeExtraData" : false,
        "autoSuspend" : false,
        "autoSuspendTimeout" : 900
    },
    "pathMappings": [
        {
            "from": "Z:\\",
            "to": "/mnt/data"
        }
    ]
}
```

## Docker

Most settings work the same way in Docker, with `config.json` stored in the container's `/Data` directory. A few are handled differently:

* [`dataPath`](#data-path) and [`database`](#database-file) are always `/PlexDataDirectory`, so mount your Plex data directory there. They can't be changed in config.json or Server Settings.
* [`host`](#listen-host) defaults to `0.0.0.0` instead of `localhost`. Don't set it to `localhost`, or the app won't be reachable from outside the container.
* [`port`](#listen-port) still controls the port inside the container, and must match the right side of `-p`/`ports` (3232 by default). To use a different port on the host, change the left side instead, e.g. `-p 8080:3232`.
* If you enable [HTTPS](#https-settings), also publish [`sslPort`](#https-port) (e.g. `-p 3233:3233`).

See the [Docker](docker) page for the full setup.

## Examples

### Minimal

Let the application figure out where the Plex data directory/database is, and use the defaults outlined above. If it can't find the data directory automatically, it starts in a settings-only mode that explains the problem and lets you fix the path in the browser.

```json
{}
```

### "Safe mode"

> **Tip**: To make changes while Plex keeps running, use [Detached Mode](detached-mode) instead. It works on a copy of the database and applies your edits all at once when you're done.

Point to a copy of your database, and disable preview thumbnails to avoid reading into the data directory. This would allow you to view existing markers (without thumbnails) and keep Plex running:

```json
{
    "database" : "/path/to/com.plexapp.plugins.library.copy.db",
    "features" : {
        "previewThumbnails" : false
    }
}
```

### Custom database

If you don't want to run this application on your Plex database directly, but still want to make use of preview thumbnails, you can specify a custom database path:

```json
{
    "database" : "C:\\Test\\com.plexapp.plugins.library.db",
    "features" : {
        "previewThumbnails" : true
    }
}
```

### Custom Path Mappings


If your server is running on Windows and you have two networked media drives, `Y:\` and `Z:\`, but you're running Marker Editor on a Linux machine with your media mounted under `/mnt/data1` and `/mnt/data2`, the following would ensure the database's Windows-based paths are converted to paths that are available on your Linux machine, allowing FFMpeg-based thumbnails to still work:

```json
{
    "database" : "/path/to/com.plexapp.plugins.library.db",
    "features" : {
        "previewThumbnails" : true,
        "preciseThumbnails" : true
    },
    "pathMappings" : [
        {
            "from" : "Y:\\",
            "to" : "/mnt/data1/"
        },
        {
            "from" : "Z:\\",
            "to" : "/mnt/data2/"
        }
    ]
}
```

### Various Adjustments

The following example
* Sets a custom Plex data path
* Uses the machine's LAN IP address to allow other devices on the local network to access the web application
* Logs as much information as possible to the console ("Too Much Information")
* Disables auto-open on boot
* Disables preview thumbnails

```json
{
    "dataPath" : "P:\\Plex\\Plex Media Server",
    "host" : "192.168.0.10",
    "logLevel" : "TMI",
    "features" : {
        "autoOpen" : false,
        "previewThumbnails" : false
    }
}
```