# Installing Marker Editor

> ⚠️ Marker Editor writes directly to Plex's database. Back up your database before making any changes.

There are three ways to run Marker Editor:

* [Pre-built packages](#pre-built-packages) for Windows, macOS, and Linux (recommended).
* [Docker](docker).
* [From source](#from-source), with Node.js.

## Pre-built Packages

Download the package that matches your system from the latest [release](https://github.com/danrahn/MarkerEditorForPlex/releases), and extract it to a new folder:

Platform|x64 (Intel/AMD)|ARM64
---|---|---
Windows|`MarkerEditor.vX.Y.Z-win32-x64.zip`|`MarkerEditor.vX.Y.Z-win32-arm64.zip`
macOS|`MarkerEditor.vX.Y.Z-darwin-x64.tar.gz`|`MarkerEditor.vX.Y.Z-darwin-arm64.tar.gz` (Apple silicon)
Linux|`MarkerEditor.vX.Y.Z-linux-x64.tar.gz`|`MarkerEditor.vX.Y.Z-linux-arm64.tar.gz`

If you're upgrading from a previous release, first delete the `node_modules` folder, then extract the new release over the old one. Your configuration and backup database won't be affected. See [Updating Marker Editor](usage#updating-marker-editor).

Each package contains the `MarkerEditor` program, a `node_modules` folder with the native SQLite module it needs, and a README. Keep them together.

### Windows

Run `MarkerEditor.exe`.

### macOS

`MarkerEditor` is signed and notarized by Apple, so you can run it directly from Terminal:

```
~ $ cd /path/to/MarkerEditorForPlex
MarkerEditorForPlex $ ./MarkerEditor
```

The first launch needs an internet connection, so macOS can verify the notarization.

If macOS refuses to open it anyway (or Terminal prints `Killed: 9`), run `./start.command` instead. It removes the download quarantine, makes sure the program is signed, and then starts Marker Editor. If macOS still refuses, open System Settings > Privacy & Security and click "Open Anyway".

### Linux

Run `MarkerEditor` by double-clicking it, or from a terminal:

```
~ $ cd /path/to/MarkerEditorForPlex
MarkerEditorForPlex $ ./MarkerEditor
```

`start.sh` does the same thing, and can be used if your file manager doesn't run programs when double-clicked. If either fails with "Permission denied", your archive tool didn't keep their permissions. Mark them as executable first:

```
MarkerEditorForPlex $ chmod +x ./MarkerEditor ./start.sh
```

## Docker

```bash
docker run -p 3232:3232 \
           -v /path/to/config:/Data \
           -v /path/to/PlexData:/PlexDataDirectory \
           -it danrahn/intro-editor-for-plex:latest
```

See [Docker](docker) for what each option means, a Docker Compose example, and how to enable FFmpeg thumbnails.

## From Source

If a pre-built package isn't available for your system, or you want to run the code yourself, you can run Marker Editor with Node.js.

### Prerequisites

Install [Node.js](https://nodejs.org/en/download/) **24** or newer. Older versions won't work.

Marker Editor uses a native SQLite module (`better-sqlite3`). Prebuilt binaries are downloaded for most systems, but if one isn't available for yours, `npm install` will build it, which needs build tools (e.g. Visual Studio Build Tools on Windows, or `python3`, `make`, and a C++ compiler on Linux and macOS).

### Download the Project

There are two ways to download this project, via `git` (recommended), or a direct .zip download.

#### Git

```
git clone https://github.com/danrahn/MarkerEditorForPlex.git
```

See GitHub's [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) documentation for other ways to clone the project.

#### Direct Download

If you don't want to set up `git`, download the [latest code](https://github.com/danrahn/MarkerEditorForPlex/archive/refs/heads/main.zip) (Code > Download ZIP on the project's home page), or the source code of a specific release from the [releases page](https://github.com/danrahn/MarkerEditorForPlex/releases), and extract it to the location of your choice.

### Install Node Packages

Open a terminal or command prompt, go to the project folder, and install the dependencies listed in [package.json](https://github.com/danrahn/MarkerEditorForPlex/blob/main/package.json):

```
cd MarkerEditorForPlex
npm install
```

Then start Marker Editor with `node app.js`. See [Launching the Web App](usage#launching-the-web-app).
