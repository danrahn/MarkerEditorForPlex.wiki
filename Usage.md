# Using Marker Editor

> ⚠️ It's recommended to always back up your database before making any manual edits. Additionally, while this application does work when PMS is running on some platforms, it's strongly recommended to shut down PMS before making changes, to help prevent any potential corruption. If you want to keep Plex running while you work, use [Detached Mode](detached-mode), which queues your changes and applies them all at once after you shut down PMS.
>
> Marker Editor does keep up with changes Plex makes while it's running, like new libraries, new or moved items, and markers Plex adds or removes, without needing a restart.

> Much of this page is also available in the app itself: click the help (?) icon in the top-right corner, next to the dark mode toggle.

> Some images may be slightly out of date as the UI gets updated over time. Any fundamental changes should be reflected below, however.

<details>
<summary>

## Table of Contents

</summary>

* [Launching the App](#launching-the-web-app)
* [Basic Usage](#finding-markers)
    * [Finding Markers](#finding-markers)
    * [Adding Markers](#adding-a-marker)
    * [Editing Markers](#editing-a-marker)
    * [Overlapping Markers](#overlapping-markers)
    * [Deleting Markers](#deleting-a-marker)
    * [Entering Timestamps](#entering-timestamps)
        * [Chapter-based Markers](#chapter-based-markers)
        * [Expression Syntax](expression-syntax)
    * [Editing Shortcuts](#editing-shortcuts)
    * [Navigation Shortcuts](#navigation-shortcuts)
* [Settings Dialog](#settings-dialog)
    * [Server Actions](#server-actions)
    * [Detached Mode](#detached-mode)
    * [Client Settings](#dark-mode)
    * [Server Settings](#server-settings)
* [Bulk Operations](#bulk-operations)
    * [Common Features](#common-features)
    * [Bulk Add](#bulk-add)
    * [Bulk Add (From Chapters)](#bulk-add-from-chapters)
    * [Bulk Shift](#bulk-shift)
    * [Bulk Delete](#bulk-delete)
* [Library-wide Options](#library-wide-options)
    * [Sorting/Filtering](#sortingfiltering)
    * [Marker Breakdown Graph](#marker-breakdown)
    * [Import/Export](#importexport)
    * [Nuke Section](#nuke-section)
* [Dealing with Purged/Re-Added Markers](#purgedre-added-markers)
    * [Resolve Strategy](#resolve-strategy)
* [Updating Marker Editor](#updating-marker-editor)

</details>


## Launching the Web App

After following the [installation](installation) instructions (and optionally setting up your [config file](configuration)), you can launch the editor. If you downloaded and extracted a package from the [releases page](https://github.com/danrahn/MarkerEditorForPlex/releases), run `MarkerEditor` (`MarkerEditor.exe` on Windows). On some systems, you may need to first open a terminal window, `cd` to the directory with `MarkerEditorForPlex`, and then run the binary:

```
~ $ cd /path/to/MarkerEditorForPlex
MarkerEditorForPlex $ ./MarkerEditor
```

See [Installation](installation#pre-built-packages) if macOS refuses to open it, or Linux says "Permission denied".

If you are running from source (Node.js 24 or newer), you can launch the editor with `node`. Open a terminal/command prompt window, navigate to the MarkerEditorForPlex folder, and run `node app.js`:

```
C:\Users\Username\Documents\MarkerEditorForPlex> node app.js
```

If Marker Editor can't find your Plex database or data directory, it opens in a settings-only mode that explains what's wrong, so you can fix the path in the browser.


If [`autoOpen`](configuration#open-browser-on-launch) is enabled, a new browser tab should open. Otherwise, navigate to [host](configuration#listen-host):[port](configuration#listen-port) in your browser. If everything worked correctly, you should see something like the following:


![MarkerEditorForPlexLanding](https://github.com/user-attachments/assets/3e8c9e13-dde3-471b-8e33-5a6ff8719364)

If you only have a single TV Show library on your server, the library should already be selected:

![SelectedLibrary](https://github.com/user-attachments/assets/5e11bb43-253a-420c-9a80-740e3b6fc9bb)

## Finding Markers

After selecting a library, you can search for a show or movie in that library. It can detect displayed titles, sort titles, and original titles (if set):

![SearchResults](https://github.com/user-attachments/assets/0ade56f3-39d5-4151-b3c6-5b030d251816)

From there, for TV libraries you can click on a show to view its individual seasons. Also note the right-hand side, which shows some overall stats about the markers of a show. This will only be visible if [`extendedMarkerStats`](configuration#extended-marker-statistics) is enabled. In the example above, we see that 153 of 156 episodes have at least one marker. In the example below (after clicking on the show), we see that it's the two specials and one episode from season 1 that don't have any markers:

![SearchSeasons](https://user-images.githubusercontent.com/7410989/182743665-0dd622f0-577c-4c8e-85de-8f99dcf93c1e.png)

Just like the show itself, you can click on an individual season to dig into the episode details, and click on an episode to see the individual markers:

![SearchEpisodes](https://user-images.githubusercontent.com/7410989/220212044-eef82047-ad6f-4eac-a5fc-85f5f80a35e6.png)

In the example above, S03E01 has three markers, with the bold 'Date Added' of the first marker indicating that it's user added/modified. Hovering over the marker will give you an exact date with more details. Additionally, if you Ctrl+Click on an episode, all marker tables will be expanded/contracted.

For movie libraries, each result is a single movie, and clicking on the row will show its associated markers, as there is no Show > Season > Episode hierarchy:

![movieSearch](https://user-images.githubusercontent.com/7410989/220211572-10b1b79d-ca0f-4766-bb1b-202cab4be900.png)

## Adding a Marker

After navigating to the movie/episode you want to add a marker to, click 'Add Marker' to open the marker editor:

![AddMarkerInitial](https://user-images.githubusercontent.com/7410989/220212172-719be535-9bcc-4ab4-afac-f8c7b309ee09.png)

If [`previewThumbnails`](configuration#use-preview-thumbnails) are enabled and the item has thumbnails available, there will be two thumbnail images in addition to the main text boxes. Pressing Enter in the text box will refresh the thumbnail, or you can enable [auto load](usage#auto-load-thumbnails) to have them refresh automatically after a short (250ms) delay. If preview thumbnails are enabled but aren't helpful in your given situation, you can click 'Hide Thumbs' to get rid of them.

> **Note**: If [`preciseThumbnails`](configuration#use-ffmpeg-for-thumbnails) are not enabled, thumbnails will not be exact. Plex defaults to thumbnail previews every 2 seconds, so the thumbnail image at 2.001 will be the same as the one at 3.999. Additionally, if Plex's advanced [`GenerateBIFKeyframesOnly`](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) setting is enabled (which it is by default), thumbnails may be even more sparse if the video has a longer keyframe interval.

Timestamps can be entered as plain milliseconds or hh:mm:ss.000, along with several other formats outlined in [Entering Timestamps](#entering-timestamps).

As an example, say I want to create a marker to skip the "previously on" segment at the beginning of the video, which starts at 0 and ends at around 30 seconds. To do that, I can enter the following [timestamps](#entering-timestamps):

![AddMarkerConfirm](https://user-images.githubusercontent.com/7410989/220212285-8842d5e0-1437-4fc4-a817-1c189e63fb4c.png)

In addition to the timestamps, on the left is a dropdown for the type of marker. If 'credits' is selected and the end of the marker is the end of the file (Ctrl+Shift+E to auto-populate it, or enter `-0`), the marker will be considered 'final', meaning Plex will use it to calculate watch status (if enabled), as well as end-of-playback behavior (e.g. send you to the PostPlay screen once it's hit). Once I click the green checkbox to confirm the addition, it gets added to the table, and as mentioned above, hovering over the 'Date Added' will give you specifics about when the marker was modified:

![AddMarkerAdded](https://user-images.githubusercontent.com/7410989/220212741-d2851ac3-3e43-490e-93a2-86e485caf731.png)

## Editing a Marker

Editing a marker is essentially identical to adding one. Instead of 'Add Marker', click 'Edit', and a similar view is displayed:

![EditMarkerInitial](https://user-images.githubusercontent.com/7410989/220212827-5f8b0e0c-7f9c-43e6-a7cc-e437a043fa51.png)

Just like adding a marker, click the green 'Confirm Edit' check icon to commit the changes:

![EditMarkerEdited](https://user-images.githubusercontent.com/7410989/220212893-b3d5d440-5bca-49be-aaed-82ae6ea0debb.png)

## Overlapping Markers

If a marker you add or edit overlaps one or more existing markers (including markers that start exactly where another one ends), a Marker Overlap dialog lists the conflicting markers and gives you three choices:

* **Merge**: Combine the markers into a single marker that covers all of them.
* **Overwrite**: Keep your marker, and delete the markers it overlaps.
* **Go Back**: Return to your add/edit without saving it, so you can adjust the timestamps.

## Deleting a Marker

As you would expect, clicking 'Delete' will delete the given marker, after confirming that you want to do so:

![DeleteConfirmation](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/5508e764-5d7f-496d-b1ed-0fe05443767c)

After which it will be removed from the table.

## Entering Timestamps

There are several ways to enter timestamps. The two simplest are using plain milliseconds and hh:mm:ss.000 syntax. A marker at exactly one hour could be either `3600000` or `1:00:00`, 2 minutes could be `120000` or `2:00`, and 4.5 seconds could be `4500`, `0:04.500`, or just `4.5`.

Negative timestamps indicate an offset from the end of the video, both for individual markers and in most bulk actions. For example, to create a credits marker that covers the last 30 seconds of an episode (or every episode in a season, with [Bulk Add](#bulk-add)), set `-0:30` as the start time and `-0` as the end time.

In addition to the plain millisecond/hms formats, there are two other ways to enter timestamps:

### Chapter-based Markers

In addition to raw timestamps, embedded chapter markers that Plex has analyzed can be used to add and edit markers as well. After clicking 'Add Marker' or 'Edit', there will be a 'Chapters' option. If no chapter data is available it will be greyed out, but otherwise clicking it will switch to chapter-based editing. Shift+Click add/edit to immediately start in chapter mode if available.

<details>
<summary>Click for preview</summary>

![MarkerEditChapters](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/c0c8b663-36e5-4d48-8af7-2f14d7aa4843)

</details>

### Expression Syntax

Timestamps can also be calculated from other markers and chapters with expressions that start with `=`, like `=I1E` (the end of the first intro) or `=C@Ch-1S + 1:00` (a credits marker one minute after the start of the last chapter). See [Expression Syntax](expression-syntax) for the full syntax.


## Editing Shortcuts

When editing/adding a marker timestamp, the following keyboard shortcuts are available:


Key|Description|`Shift+Key`|`Alt+Key`|`Alt+Shift+Key`
---|---|---|---|---
`=` (`+`)|Add 10 seconds|Add 60 seconds|Add 50 seconds|Add 5 minutes
`-`|Subtract 10 seconds|Subtract 60 seconds|Subtract 50 seconds|Subtract 5 minutes
`]`|Add 1 second|Add 0.1 seconds|Add 5 seconds|Add 0.5 seconds
`[`|Subtract 1 second|Subtract 0.1 seconds|Subtract 5 seconds|Subtract 0.5 seconds
`\`|Round to nearest second|Round to nearest 0.1|Round to nearest 5|Round to nearest 0.5
`i`|Change marker type to Intro|-|-|-
`c`|Change marker type to Credits|-|-|-
`a`|Change marker type to Ad|-|-|-
`t`|Show/hide thumbnails|-|-|-

`+`/`-` are the "big" modifiers, and `Shift` makes them bigger. Similarly, `]`/`[` are "small" modifiers, and `Shift` makes them smaller. `Alt` always multiplies by 5.

A few notes:

* `i`, `c`, `a`, and `t` only work when editing a marker in a marker table, not in bulk actions.
* In an [expression](expression-syntax) (a timestamp that starts with `=`), `-` and `=` are needed to type the expression itself, so they're replaced with `o` and `p`.
* `Enter` refreshes the preview thumbnail, `Ctrl+Enter` or `Shift+Enter` saves the marker, and `Escape` cancels the add/edit.

Outside of a marker edit, `/` jumps to the search box.

## Navigation Shortcuts

In addition to standard tab-based navigation, the following shortcuts are available when in a movie/episode/marker table:

#### When a Movie/Episode Has Focus

<table>
<thead>
<tr>
    <th rowspan="2">Base Key</th>
    <td colspan="6" style="text-align:center">Modifier(s)</td>
</tr>
<tr>
    <td>None</td><td>Ctrl</td><td>Alt</td><td>Shift</td><td>Ctrl+Shift</td>
</tr>
</thead>
<tbody>
<tr>
<td>Up Arrow</td>
<td>Previous navigable item <sup>[1] [2]</sup></td>
<td>First item <sup>[2] [3]</sup></td>
<td>Previous visible marker table</td>
<td>Previous item <sup>[2]</sup></td>
<td>First focusable item</td>
</tr>
<tr>
<td>Down Arrow</td>
<td>Next navigable item <sup>[1] [2]</sup></td>
<td>Last item <sup>[2]</sup></td>
<td>Next visible marker table</td>
<td>Next item <sup>[2]</sup></td>
<td>Last focusable item</td>
</tr>
<tr>
<td>Left Arrow</td>
<td>Hide marker table</td>
<td>Hide all marker tables</td>
</tr>
<tr>
<td>Right Arrow</td>
<td>Show marker table</td>
<td>Show all marker tables</td>
</tr>
</tbody>
</table>

<sup>1. Previous/next navigable item. It could be the last row of the previous base item's marker table, a bulk action, or another movie/episode row.</sup><br>
<sup>2. Also applies when a Show/Season is focused.</sup><br>
<sup>3. Does not include header rows like section options, bulk actions, and 'back to seasons/results'.</sup>

### When a Marker Table Has Focus

<table>
<thead>
<tr>
    <th rowspan="2">Base Key</th>
    <td colspan="6" style="text-align:center">Modifier(s)</td>
</tr>
<tr>
    <td>None</td><td>Ctrl</td><td>Alt</td><td>Shift</td><td>Ctrl+Shift</td><td>Ctrl+Alt+Shift</td>
</tr>
</thead>
<tbody>
<tr>
<td>Up Arrow</td>
<td>Previous row or base item</td>
<td>Jump to first table row <sup>[1]</sup></td>
<td>Jump to previous base row</td>
<td>Jump to previous visible table</td>
<td>Jump to first focusable item</td>
<td>Jump to first visible table</td>
</tr>
<tr>
<td>Down Arrow</td>
<td>Next row or base item</td>
<td>Jump to last table row <sup>[1]</sup></td>
<td>Jump to next base row</td>
<td>Jump to next visible table</td>
<td>Jump to last focusable item</td>
<td>Jump to last visible table</td>
</tr>
<tr>
<td>Left Arrow</td>
<td>Previous row input</td>
<td>Jump to first row input</td>
</tr>
<tr>
<td>Right Arrow</td>
<td>Next row input</td>
<td>Jump to last row input</td>
</tr>
</tbody>
</table>

<sup>1. If a dropdown is currently focused, goes to the next/previous row, as a normal up/down changes the selected option.</sup>

## Settings Dialog

There are several client-side settings that can be configured by clicking on the cog next to the main web app title:

![SettingsDialog](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/48769047-4d77-48e1-ba91-c874d9255649)

### Server Actions

In the top-right of the settings dialog, there are three icons, or four if [authentication](configuration#authentication-settings) is enabled.

#### Pause Server

The left-most icon will pause the application (after confirmation). If you play it safe (as recommended) and shut down Plex before editing markers, but want to continue using Plex after making some edits, you can pause the server, which will disconnect from the Plex database and allow you to safely run Plex without completely shutting down the application. When you want to start editing markers again, simply click Resume:

![UnpauseServer](https://user-images.githubusercontent.com/7410989/182750041-e0b3a9b2-b5ce-421c-b1a0-12e908d4677e.png)

The server can also pause itself after a period of inactivity, if [auto-suspend](configuration#auto-suspend) is enabled.

Pausing isn't available while [Detached Mode](detached-mode) is active, since Marker Editor is already disconnected from Plex's database.

#### Restart Server

If you want to restart the server (e.g. if you changed `config.json` and want to reload with the new settings), you can click the middle restart icon. After confirmation, the server will disconnect from everything, reload the configuration file, and start fresh.

#### Shutdown Server

If you want to cleanly shut down the server, click the shutdown icon. Note that Ctrl+C in the console window you used to start the application will also perform a clean shutdown.

#### Logout

If [authentication](configuration#authentication-settings) is enabled, the last icon signs you out.

### Detached Mode

Clicking "Detached Mode" opens the Detached Mode dialog, where you can start, review, commit, or discard a Detached Mode session. See [Detached Mode](detached-mode).

### Dark Mode

As the name implies, enables or disables dark mode. By default, the application will try to determine your browser/system theme and follow that, but it can be overridden both here, and using the toggle in the top-right of the application:

![DarkModeToggle](https://user-images.githubusercontent.com/7410989/220212983-f04ec5a1-0ea9-4a80-bb9c-3b9fd36f65fc.png)

<details>
<summary>Click to view light theme</summary>

<details>
<summary>Click to also view light theme bulk action overlay</summary>

![LightThemeOverlay](https://user-images.githubusercontent.com/7410989/187049818-b3a2c884-45f1-4dc7-93bd-6d9c9f247b61.png)

</details>

![LightTheme](https://user-images.githubusercontent.com/7410989/182748321-ffd670bc-dc9d-4dff-a147-bb0aaf7a9edf.png)

</details>

### Remember Selected Library

If enabled, will remember the last library you selected so you don't have to select it from the dropdown after every reload.

### Enable Thumbnail Previews

Even if your files have preview thumbnails and [`previewThumbnails`](configuration#use-preview-thumbnails) is enabled, you might not want to display them at all. Unchecking this will do that.

### Collapse Thumbnails

This is a middle ground between the default behavior of displaying thumbnails whenever adding or editing a marker, and disabling thumbnails completely. If enabled, thumbnails will be collapsed by default, with the option to show them by clicking 'Show Thumbs':

![ShowThumbs](https://user-images.githubusercontent.com/7410989/182748772-98baa17b-5a07-4ed1-8837-bfe9694f356d.png)

### Auto Load Thumbnails

If enabled, preview thumbnails will load automatically for the current timestamp after a very brief period of inactivity so that you don't have to press 'Enter' every time you want to view a new thumbnail.

### Extended Marker Stats

Even if [`extendedMarkerStats`](configuration#extended-marker-statistics) are enabled, you might not care about all the extra information right now. Disabling this will show simpler data in the right column of results, only showing the number of episodes in a show/season instead of full marker statistics:

![BasicDetails](https://user-images.githubusercontent.com/7410989/182749022-c391e8b8-3215-4728-b51e-cb9ab68d43fd.png)

### Remember User Choices

This setting determines how "sticky" your choices are. As an example, the bulk add dialog defaults to timestamp-based intro markers, and the add will fail if any markers overlap with existing ones. If Remember User Choices is set to "Don't Remember," those defaults will be applied every time the bulk add dialog is launched. However, if set to "Per Session," any modifications to the default options will be remembered until the browser tab is closed or refreshed. As you would expect, setting this to "Across Sessions" will remember your choices across browser sessions.

Currently, this setting affects bulk actions (add, shift, delete) as well as adding individual markers.

### Log Level

This sets the log level of the browser's developer console. The server's log level is set separately, in [Server Settings](configuration#log-level). If something isn't working as expected and you want to debug an issue, or just want to get more details about what the application is doing, you can set it to `Verbose` (or if you want too much information, `TMI`). Or if you don't want log messages cluttering your console windows you can set it to `Warn` or `Error`. For most people, the default of `Info` is fine.

### Server Settings

Clicking "Server Settings" will display the server settings dialog, allowing you to change core server configuration settings, as outlined in [Marker Editor Configuration](configuration#main-settings).

## Bulk Operations

In addition to adding/editing/deleting individual markers, operations can also be done on an entire show or season  (bulk actions are not available at the movie or episode level).

When navigating to a particular item, the first result row will be the Bulk Actions row, with buttons containing the available actions:
![BulkActionRow](https://user-images.githubusercontent.com/7410989/187046412-cc0032b4-06a2-4c44-8187-acee26e37a08.png)


### Common Features

When performing any bulk operation, there will be a customization option that will display a table of all markers/episodes affected:

![BulkActionTable](https://user-images.githubusercontent.com/7410989/187046661-dd7eb80a-a653-4193-b34d-790fd57bfa22.png)

As you would expect, clicking the checkbox will check/uncheck the row, and clicking the checkbox in the table header will check/uncheck all rows. Any rows that are unchecked will not have the bulk operation applied. Multiselect is also supported by clicking anywhere else in the row. Following most file explorers, Ctrl+Clicking a row will select/unselect it, Shift+Clicking a row will select everything between the current row and the previously selected row (unselecting everything else), and Ctrl+Shift+Clicking will select (or unselect) everything between the current row and the previously selected row, preserving any other selected items. Two checkboxes will appear next to the first selected item in the list once 2 or more rows are selected, which allows you to check/uncheck all selected items.

<details>
<summary>Expand to see a multiselect example</summary>

![BulkActionMultiSelect](https://user-images.githubusercontent.com/7410989/187047866-98d422e6-d6a9-403b-824f-156f5e85c360.gif)

</details>
<br>

### Bulk Add

![BulkAdd](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/d3b8a68c-9a87-43d3-aaee-1eed155876a4)

With the bulk add dialog, you can add a marker with the given timestamp to all episodes of a show or season. However, this may result in conflicts with existing markers, and there are several ways to handle those conflicts, selected via the Apply Action dropdown:

* **Fail**: If any added marker conflicts with an existing marker, fail the entire operation. This will ensure that you don't end up in a state where some episodes don't have the marker applied, while others do. When this action is selected and the customization table is visible, markers that will cause the operation to fail will be shown in red.
    <details>
    <summary>Expand to view overlap error example</summary>

    ![BulkAddFailTable](https://user-images.githubusercontent.com/7410989/187048605-691933ac-fac5-40de-ba4e-e30bdb146b36.png)

    </details>
    <br>

* **Overwrite**: If any added marker conflicts with existing markers, delete the existing markers. This can be helpful in cases where Plex's autogenerated markers are incorrect, and you want to essentially combine a bulk delete with a bulk add. The customization table will look the same as the Fail table above, except the overlapping markers will be deleted when you attempt to apply the operation.

* **Merge**: If any added markers conflict with existing markers, merge them into the existing markers. In the customization table, the start/end time will be adjusted to display the merged marker bounds, and shown in yellow.

    <details>
    <summary>Expand to view overlap warning example</summary>

    ![BulkAddMergeTable](https://user-images.githubusercontent.com/7410989/187048705-a723a885-147f-4b5e-b58e-21aed31d77dc.png)

    </details>
    <br>

* **Ignore**: If any added markers conflict with existing markers, only apply the marker to episodes that have no conflicting markers, ignoring the others. In the customization table, the start/end time will be shown in red, and the text greyed out.

    <details>
    <summary>Expand to view ignored marker error</summary>

    ![BulkAddIgnoreTable](https://user-images.githubusercontent.com/7410989/187048775-231d37db-eddf-444d-8063-a135b4a0e063.png)

    </details>
    <br>

In all of these cases, if a start/end time is yellow/red, hovering over the timestamp will display a tooltip indicating what marker(s) conflict with the bulk add.

### Bulk Add (From Chapters)

In addition to the standard bulk add process above, markers can also be bulk added based on chapter data, assuming at least one episode being modified has chapter data available. Clicking the 'Chapter Mode' button will adjust the UI:

![BulkAddChapterMode](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/0da79385-dcca-46ba-8334-34db5b435683)

The Baseline episode will be used to calculate markers for everything else in the customization table. Since there aren't any guarantees that a particular chapter will be shared across all episodes, there is some fuzzy matching involved. There are four levels of confidence:

1. Most confident - the episode has a chapter name that matches the currently selected chapter in the baseline. These episodes will be highlighted in green in the customization table.
2. Moderately confident - the episode has a partial match - either the start or end matches the name or timestamp of the baseline chapters. These will be highlighted yellow in the customization table.
3. Low confidence - the episode has chapter data to compare, but a timestamp/name match could not be found. The chapter with the closest timestamp will be selected. These will also be highlighted yellow in the customization table.
4. No confidence - the episode doesn't have any chapter data, so no comparisons can be made. Timestamps fall back to the baseline's chapter timestamps. These will be highlighted red in the customization table.

In all the above cases, hovering over the title will show a tooltip explaining what calculation was done.

<details>
<summary>Expand for example</summary>

![BulkAddChapterCustomizationTable](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/bef7f308-76fd-43b1-a4a5-a61559fe167d)

</details>

However, there may be scenarios where the fuzzy matching doesn't match chapters correctly. In this case, there's also the option to force index matches. This means that regardless of the underlying timestamps, the same chapter number will be used across all episodes. That is, if the baseline is using the 10th chapter, all other episodes will also use the 10th chapter, even if there is another chapter that more closely matches the baseline chapter's timestamp.

### Bulk Shift

![BulkShift](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/c4dc76f0-13a7-4f87-a686-889220450e46)

The bulk shift operation allows you to shift all markers for a given show/season by a set amount of time. Like the bulk add operation and modifying individual markers, the offset can be specified with either millisecond values or mm:ss[.000]. Adding a negative in front of the time will shift the markers backwards.

If you only want to shift the start or end, but not both, you can check 'Shift start and end times separately', which will allow you to choose custom start and end shift times.

There are two ways to attempt to apply the shift, 'Apply' and 'Force Apply', outlined below.

#### Apply

This will try to apply the given time shift to all applicable markers. There are several cases where this will fail to apply:
1. When the customization table isn't showing:
    * There are episodes with multiple markers.
    * The shift results in at least one marker being completely pushed off the start or end of the episode.
2. When the customization table is showing:
    * There are episodes with multiple markers that haven't been addressed in the customization table.
    * There are markers where the shift would cut off the start or end of the marker.
    * The shift results in at least one marker being completely pushed off the start or end of the episode.

If the operation fails and the customization table isn't showing, it will subsequently be displayed.

#### Force Apply

This will attempt to force apply the shift to all applicable markers, even if some episodes have multiple markers. However, it will still fail if the shift results in at least one marker being completely pushed off the start or end of the episode. If the customization table is showing, any unchecked markers will also be ignored.

If the operation fails and the customization table isn't showing, it will subsequently be displayed.

#### Customize

Selecting this will show a table of all applicable markers, their existing timestamps, and their potential new timestamps. In the ideal case, the shifted times will be green, as there are no conflicts.

<details>
<summary>(Expand to view ideal case example)</summary>

![BulkShiftNoConflicts](https://user-images.githubusercontent.com/7410989/187048914-71bff47e-a4d7-4919-9cd6-d47b76a7cd7b.png)

</details>
<br>

If a shift causes a the start/end of a marker to be cut off, the time will be displayed in yellow.

<details>
<summary>(Expand to view trimmed marker example)</summary>

![BulkShiftCutoff](https://user-images.githubusercontent.com/7410989/187048960-1321181e-68ba-4704-9968-3d062adfa905.png)

</details>
<br>

If a shift causes a marker to be cut off completely, it will be displayed in red, and won't be applied, even if checked (also indicated by the greyed out times shifting from the old times to the new times):

<details>
<summary>(Expand to view completely trimmed marker example)</summary>

![BulkShiftCompleteCutoff](https://user-images.githubusercontent.com/7410989/187049016-24b7a1e0-3e65-4157-acc2-17adfc0c0ed6.png)

</details>
<br>

If an episode has multiple markers, the SXXEYY text will start out yellow and unchecked.

<details>
<summary>(Expand to view multi-marker episode example)</summary>

![BulkShiftUnresolved](https://user-images.githubusercontent.com/7410989/187049057-5e30ff35-14b9-4d47-ac25-356115d96e1f.png)

</details>
<br>

Checking one marker in the episode will mark all linked rows that are unchecked in red, indicating the shift won't be applied to them. 'Apply' will not continue until all marker groups are resolved (i.e. at least one marker in the group is checked)

<details>
<summary>(Expand to view resolved multi-marker episode example)</summary>

![BulkShiftResolved](https://user-images.githubusercontent.com/7410989/187049119-1940bf01-f966-4523-9d94-73e3f163b21f.png)

</details>
<br>

### Bulk Delete

![BulkDelete](https://user-images.githubusercontent.com/7410989/187049166-cae46397-231d-44f0-aa9b-54c0c375b06e.png)

As the name implies, the Bulk Delete action allows you to delete all markers for a given show/season. Selecting Customize will allow you to ignore specific markers. Checked/red markers will be deleted. You can also quickly filter to a specific marker type.

<details>
<summary>(Expand to view bulk delete customization example)</summary>

![BulkDeleteCustomize](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/24b15976-fef9-4a3e-83f5-54fadfaa63d9)

</details>
<br>

## Library-wide Options

The following options are available at the library-level, accessible via 'Section Options' at the top of the library listing:

![SectionOptions](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/70e58882-a3e4-4661-9465-b33c1d83f8ba)

Inside the 'More...' menu are the marker breakdown chart, marker import/export, [Detached Mode](detached-mode), and 'delete all markers':

![SectionOptionsMenu](https://github.com/user-attachments/assets/0e760dba-9fda-4e9f-a7b6-33507168e280)

### Sorting/Filtering

Clicking on 'Sort/Filter' will bring up a simple menu that allows you to filter results based on the number of markers an item has, and sort by title, marker count, and marker percentage (TV libraries only):

![SortFilterMenu](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/70c0ece7-9cc3-4230-928c-e35279538f32)

Both sorting and filtering is pretty basic right now, simply letting you find items with a marker count less than, equal to, or greater than a given number. If a value is not provided, that marker type will not be filtered.

When a sort or filter is active, the button will be highlighted, with a tooltip describing the current sort/filter applied. Also, if any items have been filtered out of the current view, a filter icon will be visible, with a tooltip explaining how many items have been hidden:

![FilteredView](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/5c3ee203-216b-4ce1-b3be-012112077560)


### Marker Breakdown

Another feature of the Marker Editor is a high-level breakdown of marker counts in your library. This is located in the 'More...' menu shown above. Selecting Marker Breakdown Chart will load a pie chart breaking down marker counts, and hovering over a particular segment will tell you the marker count that it represents

<details>
<summary>Click to see example marker breakdown</summary>

![MarkerBreakdown](https://user-images.githubusercontent.com/7410989/182751303-7067d20a-6fd5-4200-92d8-c0fc2248d65d.png)

</details>

### Import/Export

Import/export allows you to save all markers in your database to a file that can then be imported at a later date. The import/export options are in the 'More...' menu.

The exported markers are tied to the movie's/episode's GUID, meaning that you could export markers from one server and import them into another server, as long as both servers/libraries used the same agent. 

#### Export

Clicking 'Export' will bring you to a confirmation screen, optionally allowing you to export markers from all libraries, not just the current one. From there, confirming 'Export' will download the exported marker file:

![image](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/977c3a04-d84d-45a5-bd2a-014af0e8895c)


#### Import

In the same 'More...' menu, 'Import markers' will take you the Import screen:

![ImportMenu](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/34a137b0-3e17-4cc9-b4da-da6c53162d18)

There are three fields to fill out:

* **Select a file**: 'Choose File' will open up a file picker, where you can select your previously exported file from your filesystem.
* **Apply to all libraries**: This checkbox controls whether the markers in the imported file should be applied to all libraries or just the currently selected one. As mentioned above, the markers are tied to a Plex GUID, so as long as libraries are using the same agent, they can be applied to all libraries of the same type.
* **Conflict Resolution Type**: This determines what to do when markers in the imported file conflict with existing markers. These options behave the same as the purged marker restoration options listed [below](#resolve-strategy).

Once everything is in place, click 'Import' to import the markers. Rows in the file that aren't valid markers (e.g. an unknown marker type, or a start that isn't before the end) are skipped and counted as ignored, instead of failing the whole import. If the operation succeeded, you'll be taken to a screen summarizing what happened:

![ImportSuccess](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/315b6274-280d-4b0d-956d-d57d7ea4d9e6)


### Nuke Section

If you want to delete all markers from a section, custom or otherwise, you can select 'Delete all markers' from the section options menu. As the name implies, this will delete _all_ markers from the library, in addition to wiping out any backup information associated with the library, meaning the operation cannot be undone:

![Nuke](https://github.com/danrahn/MarkerEditorForPlex/assets/7410989/9fe23017-ba8d-408f-bf9d-eb35a724ccb2)

Because of its destructive nature, you must type `DELETE` into the text field before confirming the action. A dropdown is also provided, allowing you to delete all markers, or just a specific marker type.

One thing to note, however, is that this _won't_ get rid of Plex's intro detection data that is stored in the blobs database, or (unless [Write Extra Data](configuration#write-extra-data) is enabled) as `extra_data` in the `media_parts` table of the main database. So for now, if you're hoping to delete all markers and start intro analysis from scratch, you'll have to do that yourself by running some variation of the following on your blobs database:

```sql
DELETE FROM blobs WHERE blob_type=5;
```

That will delete all intro detection data for all episodes in your server, allowing (and forcing) intro detection to run again when an episode is reanalyzed.

## Purged/Re-Added Markers

Unfortunately, there are some scenarios that will cause Plex to reset markers for an item (remove added markers, reset edited markers, and re-add deleted markers). Reanalyzing a season, or adding a new episode to an existing season will reset the markers for that season. Similarly, analyzing a movie will wipe out customizations for that movie. This application tries to account for this by recording all user actions in a separate database, and checking those actions against the markers in the Plex database at startup and each time you load a library. Markers that Plex resets while Marker Editor is running are picked up without a restart.

> **Note**: Library-level purged marker detection is only available if [`extendedMarkerStats`](configuration#extended-marker-statistics) are enabled.

After selecting a library, if [`extendedMarkerStats`](configuration#extended-marker-statistics) are enabled the application has detected that purged markers exist, there will be a 'Purged Markers Found' indicator in the top Section Options header. Clicking this will launch an overlay with all reset markers that have been found:

![PurgeOverlay](https://user-images.githubusercontent.com/7410989/220214600-30951570-8a8f-4228-bdff-7f03cba85586.png)

From there, you can choose whether to restore the missing markers or ignore them, at either the individual marker level, the show/movie level, or the entire library level. As one might expect, restoring will attempt to add the marker back to the database, while ignoring them will not add the marker back to the database, but instead prevent it from ever being displayed again.

### Resolve Strategy

In some cases, the markers that were purged overlap with existing markers, for example if you bulk-shifted intro markers 2 seconds because Plex showed the skip button too soon. In those cases, there are several resolution strategies that can be used:

![PurgeConflictOptions](https://user-images.githubusercontent.com/7410989/220214858-fe163a3c-8968-45f1-ab25-7bf605a29352.png)

1. **Overwrite**: If any existing markers overlap with the restored marker, delete the existing marker.
This is useful if you previously tweaked Plex-generated markers and analyzing the item reset them.
2. **Merge**: If any existing markers overlap with the restored marker, merge them into one marker that spans the full length of both.
3. **Ignore**: If any existing markers overlap with the restored marker, keep the existing marker and permanently ignore the purged marker.

&nbsp;

Outside of the main purge dialog, there will also be an indication of purged markers when digging into individual shows (and at the search result level if [`extendedMarkerStats`](configuration#extended-marker-statistics) are enabled), in the form of a warning triangle that will indicate the number of purged markers when hovering over it:

![PurgeIcons](https://user-images.githubusercontent.com/7410989/182752811-b7988b48-9537-42e3-b342-1029ecb1986b.png)

When clicking on the icon, a dialog similar to the one above will appear, scoped down to whatever item you drilled down into.

## Updating Marker Editor

In the web app, a banner should appear when a new version is available:

![image](https://user-images.githubusercontent.com/7410989/189968268-0d450fc6-63c2-4795-a2dc-06b357911832.png)

If you don't want to upgrade yet, choose when you want to be reminded next (if at all for this version), and 'Ignore for Now'. Otherwise, 'Go to Release' will take you to the latest release. To upgrade, first shut down Marker Editor. From there, the update process depends on how you installed it. In every case, your configuration (`config.json`) and backup database (the `Backup` folder) are kept:

* **Pre-built package** (Windows, macOS, or Linux): delete the `node_modules` folder, then download the latest release for your platform and extract it to the same folder as the previous release, overwriting the existing files. On macOS and Linux, see [Installation](installation#pre-built-packages) if the new version won't start.
* **Docker**: pull the new image (`docker pull danrahn/intro-editor-for-plex:latest`, or `docker compose pull`), then recreate the container. Your configuration and backups live in the `/Data` volume. See [Docker](docker#updating).
* **Source download**: download the latest source .zip/.tar.gz and extract it to the same location as the previous release, overwriting all contents. To ensure a clean state, you can first delete everything except the `Backup` folder and `config.json`. Then run `npm install` to pick up any new dependencies and remove old ones. Check the release notes in case the required Node.js version changed.
* **`git clone`**: check out the latest release's tag (replacing `v2.10.0` below with the tag shown on the release page), then run `npm install`:

      $ git pull
      $ git checkout tags/v2.10.0
      $ npm install

  If you want to create a permanent branch for the release:

      $ git checkout tags/v2.10.0 -b v2.10.0
