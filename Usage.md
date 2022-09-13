# Using Intro Editor for Plex

> ⚠️ It's recommended to always back up your database before making any manual edits. Additionally, while this application does work when PMS is running, it's strongly recommended to shut down PMS before performing any actions, both to help prevent any potential corruption, and because many aspects of this application don't expect Plex to add episodes/modify markers while the application is running.

<details>
<summary>

## Table of Contents

</summary>

* [Launching the App](#launching-the-web-app)
* [Basic Usage](#finding-intro-markers)
    * [Finding Intro Markers](#finding-intro-markers)
    * [Adding Intro Markers](#adding-an-intro-marker)
    * [Editing Intro Markers](#editing-an-intro-marker)
    * [Deleting Intro Markers](#deleting-an-intro-marker)
* [Settings Dialog](#client-settings)
    * [Server Actions](#server-actions)
    * [Client Settings](#dark-mode)
* [Bulk Operations](#bulk-operations)
    * [Common Actions](#common-features)
    * [Bulk Add](#bulk-add)
    * [Bulk Shift](#bulk-shift)
    * [Bulk Delete](#bulk-delete)
* [Marker Breakdown Graph](#marker-breakdown)
* [Dealing with Purged Markers](#purged-markers)
* [Updating Intro Editor for Plex](#updating-intro-editor)

</details>


## Launching the Web App

After following the [installation](installation) instructions (and optionally setting up your [config file](configuration)), you can launch the editor. If you downloaded and extracted the Windows executable, simply double-click `IntroEditorForPlex.exe`. Otherwise, you can launch the intro editor with `node`. Open a terminal/command prompt window, navigate to the IntroEditorForPlex folder, and run `node app.js`:

```
C:\Users\Username\Documents\IntroEditorForPlex> node app.js
```


If [`autoOpen`](configuration#autoopen) is enabled, a new browser tab should open. Otherwise, navigate to [host](configuration#host):[port](configuration#port) in your browser. If everything worked correctly, you should see something like the following:


![IntroEditorForPlexLanding](https://user-images.githubusercontent.com/7410989/182742348-70304c2e-628e-4f8f-b454-f330e28f3616.png)

If you only have a single TV Show library on your server, the library should already be selected:

![SelectedLibrary](https://user-images.githubusercontent.com/7410989/182742478-fc90ac75-94d1-407d-bcaa-13c692ffb60d.png)

## Finding Intro Markers

After selecting a library, you can search for a show in that library. It can detect displayed titles, sort titles, and original titles (if set):

![SearchResults](https://user-images.githubusercontent.com/7410989/182743325-13632760-9230-426e-ad9d-e07cb55884dd.png)

From there, you can click on a show to view its individual seasons. Also note the right-hand side, which shows some overall stats about the markers of a show. This will only be visible if [`extendedMarkerStats`](configuration#extendedmarkerstats) is enabled. In the example above, we see that 153 of 156 episodes have at least one intro marker. In the example below (after clicking on the show), we see that it's the two specials and one episode from season 1 that don't have any markers:

![SearchSeasons](https://user-images.githubusercontent.com/7410989/182743665-0dd622f0-577c-4c8e-85de-8f99dcf93c1e.png)

Just like the show itself, you can click on an individual season to dig into the episode details, and click on an episode to see the individual markers:

![SearchEpisodes](https://user-images.githubusercontent.com/7410989/182744029-b0700053-5717-44f7-be0e-d9b7bc684f5a.png)

In the example above, S03E01 has two markers, with the bold 'Date Added' of the first marker indicating that it's user added/modified. These extra details are only available if [`pureMode`](configuration#puremode) is disabled, and hovering over the marker will give you an exact date with more details. Additionally, if you Ctrl+Click on an episode, all marker tables will be expanded/contracted.

## Adding an Intro Marker

After navigating to the episode you want to add a marker to, click 'Add Marker' to open the marker editor:

![AddMarkerInitial](https://user-images.githubusercontent.com/7410989/182744827-7c4aa10d-40d6-49fe-b79c-07c3fffd4fa5.png)

If [`previewThumbnails`](configuration#previewthumbnails) are enabled and the episode has thumbnails available, there will be two thumbnail images in addition to the main text boxes. Pressing Enter in the text box will refresh the thumbnail, or you can enable [auto load](usage#auto-load-thumbnails) to have them refresh automatically after a short (250ms) delay. If preview thumbnails are enabled but aren't helpful in your given situation, you can click 'Hide Thumbs' to get rid of them.

> **Note**: If [`preciseThumbnails`](configuration#precisethumbnails) are not enabled, thumbnails will not be exact. Plex defaults to thumbnail previews every 2 seconds, so the thumbnail image at 2.001 will be the same as the one at 3.999. Additionally, if Plex's advanced [`GenerateBIFKeyframesOnly`](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) setting is enabled (which it is by default), thumbnails may be even more sparse if the video has a longer keyframe interval.

When setting the timestamps, two syntaxes are supported, plain milliseconds, and hh:mm:ss.000. A marker at exactly one hour could be either `3600000` or `1:00:00`, 2 minutes could be `120000` or `2:00`, and 4.5 seconds could be `4500`, `0:04.500`, or just `4.5`.
In this case, I want to create a marker to skip the "previously on XYZ" segment at the beginning of the video, which starts at 0, and ends at around 35 seconds:

![AddMarkerConfirm](https://user-images.githubusercontent.com/7410989/182746790-3af076fc-593f-4ba8-8097-04a51a72fc77.png)

Once I click the green checkbox to confirm the addition, it gets added to the table, and as mentioned above, hovering over the 'Date Added' will give you specifics about when the marker was modified:

![AddMarkerAdded](https://user-images.githubusercontent.com/7410989/182746956-49000f7c-07e2-47aa-bc7d-64745b0f8d2d.png)

## Editing an Intro Marker

Editing an intro marker is essentially identical to adding one. Instead of 'Add Marker', click 'Edit', and a similar view is displayed:

![EditMarkerInitial](https://user-images.githubusercontent.com/7410989/182747293-17b1f68c-9d3e-4fb7-8def-2e05300172d7.png)

Just like adding a marker, click the green 'Confirm Edit' check icon to commit the changes:

![EditMarkerEdited](https://user-images.githubusercontent.com/7410989/182747375-0fdeee60-1042-4c08-8cc7-c491278b8b84.png)

## Deleting an Intro Marker

As you would expect, clicking 'Delete' will delete the given marker, after confirmation that you want to do so:

![DeleteConfirmation](https://user-images.githubusercontent.com/7410989/182747641-a851086f-6fe7-4326-acde-55babd30a81b.png)

After which it will be removed from the table.

## Client Settings

There are several client-side settings that can be configured by clicking on the cog next to the main web app title:

![SettingsDialog](https://user-images.githubusercontent.com/7410989/182747916-9d92e78d-3ffb-4010-a065-94203d81a998.png)

### Server Actions

In the top-right of the settings dialog, there are three icons

#### Pause Server

The left-most icon will pause the application (after confirmation). If you play it safe (as recommended) and shut down Plex before editing intro markers, but want to continue using Plex after making some edits, you can pause the server, which will disconnect from the Plex database and allow you to safely run Plex without completely shutting down the application. When you want to start editing markers again, simply click Resume:

![UnpauseServer](https://user-images.githubusercontent.com/7410989/182750041-e0b3a9b2-b5ce-421c-b1a0-12e908d4677e.png)

#### Restart Server

If you want to restart the server (e.g. if you changed `config.json` and want to reload with the new settings, or Plex was running at the same time (not recommended) and some new episodes were added), you can click the middle restart icon. After confirmation, the server will disconnect from everything, reload the configuration file, and start fresh.

#### Shutdown Server

If you want to cleanly shut down the server, click the right-most icon. Note that Ctrl+C in the console window you used to start the application will also perform a clean shutdown.

### Dark Mode

As the name implies, enables or disables dark mode. By default, the application will try to determine your browser/system theme and follow that, but it can be overridden both here, and using the toggle in the top-right of the application:

![DarkModeToggle](https://user-images.githubusercontent.com/7410989/182748093-68ea1f3a-5be7-4d95-be36-5c8b9cff80b6.png)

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

Even if your episodes have preview thumbnails and [`previewThumbnails`](configuration#previewthumbnails) is enabled, you might not want to display them at all. Unchecking this will do that.

### Collapse Thumbnails

This is a middle ground between the default behavior of displaying thumbnails whenever adding or editing a marker, and disabling thumbnails completely. If enabled, thumbnails will be collapsed by default, with the option to show them by clicking 'Show Thumbs':

![ShowThumbs](https://user-images.githubusercontent.com/7410989/182748772-98baa17b-5a07-4ed1-8837-bfe9694f356d.png)

### Auto Load Thumbnails

If enabled, preview thumbnails will load automatically for the current timestamp after a very brief period of inactivity so that you don't have to press 'Enter' every time you want to view a new thumbnail.

### Extended Marker Stats

Even if [`extendedMarkerStats`](configuration#extendedmarkerstats) are enabled, you might not care about all the extra information right now. Disabling this will show simpler data in the right column of results, only showing the number of episodes in a show/season instead of full marker statistics:

![BasicDetails](https://user-images.githubusercontent.com/7410989/182749022-c391e8b8-3215-4728-b51e-cb9ab68d43fd.png)

### Log Level

This will affect both the client and server log level. If something isn't working as expected and you want to debug an issue, or just want to get more details about what the application is doing, you can set it to `Verbose` (or if you want too much information, `TMI`). Or if you don't want log messages cluttering your console windows you can set it to `Warn` or `Error`. For most people, the default of `Info` is fine.

## Bulk Operations

In addition to adding/editing/deleting individual markers, operations can also be done on an entire show or season.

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

![BulkAdd](https://user-images.githubusercontent.com/7410989/187048356-21759181-8e77-49c9-9276-e07923f6f8c2.png)

With the bulk add dialog, you can add a marker with the given timestamp to all episodes of a show or season. However, this may result in conflicts with existing markers, and there are several ways to handle those conflicts, selected via the Apply Action dropdown:

* **Fail**: If any added marker conflicts with an existing marker, fail the entire operation. This will ensure that you don't end up in a state where some episodes don't have the marker applied, while others do. When this action is selected and the customization table is visible, markers that will cause the operation to fail will be shown in red.
    <details>
    <summary>Expand to view overlap error example</summary>

    ![BulkAddFailTable](https://user-images.githubusercontent.com/7410989/187048605-691933ac-fac5-40de-ba4e-e30bdb146b36.png)

    </details>
    <br>

* **Merge**: If any added markers conflict with existing markers, merge them with into the existing markers. In the customization table, the start/end time will be adjusted to display the merged marker bounds, and shown in yellow.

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

In all three cases, if a start/end time is yellow/red, hovering over the timestamp will display a tooltip indicating what marker(s) conflict with the bulk add.

### Bulk Shift

![BulkShift](https://user-images.githubusercontent.com/7410989/185811740-006ba13b-0d89-4574-9776-d3442a7fa10f.png)

The bulk shift operation allows you to shift all markers for a given show/season by a set amount of time. Like the bulk add operation and modifying individual markers, the offset can be specified with either millisecond values or mm:ss[.000]. Adding a negative in front of the time will shift the markers backwards.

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

As the name implies, the Bulk Delete action allows you to delete all markers for a given show/season. Selecting Customize will allow you to ignore specific markers. Checked/red markers will be deleted.

<details>
<summary>(Expand to view bulk delete customization example)</summary>

![BulkDeleteCustomize](https://user-images.githubusercontent.com/7410989/187049251-06048e14-2461-48a2-8c3f-30163cc39b4d.png)

</details>
<br>

## Marker Breakdown

Another feature of Intro Editor for Plex is a high-level breakdown of marker counts in your library. If [`extendedMarkerStats`](configuration#extendedmarkerstats) is enabled, the breakdown should appear quickly. Otherwise, the application will scan all markers in the library to create the breakdown, which may take some time depending on the size of your library. Hovering over a particular segment will tell you the marker count that it represents

<details>
<summary>Click to see example marker breakdown</summary>

![MarkerBreakdown](https://user-images.githubusercontent.com/7410989/182751303-7067d20a-6fd5-4200-92d8-c0fc2248d65d.png)

</details>

## Purged Markers

Unfortunately, there are some instances where Plex will wipe out the markers for a particular season. One known scenario is when a new file is added to a season, though there may be others. This application tries to account for this by recording all user actions in a separate database, and on app boot checking those actions against all markers in the Plex Database.

> **Note**: Purged marker detection is only available if both [`extendedMarkerStats`](configuration#extendedmarkerstats) _and_ [`backupActions`](configuration#backupactions) are enabled.

After selecting a library, there will be a 'Find Purges' button below 'Marker Breakdown'. Clicking this will initiate the search for purged markers, and launch an overlay with the results. In the ideal case this will show a message indicating that no purged markers were found, but if any were found, they will be displayed:

![PurgeOverlay](https://user-images.githubusercontent.com/7410989/182752398-dbd31bd4-b0d0-49dc-a1ad-b52461e5ee3b.png)

From there, you can choose whether to restore the missing markers or ignore them, at either the individual marker level, the show level, or the entire library level. As one might expect, restoring will attempt to add the marker back to the database, while ignoring them will not add the marker back to the database, but instead prevent it from ever being displayed again.

Outside of the main purge dialog, there will also be an indication of purged markers when digging into individual shows, in the form of a warning triangle that will indicate the number of purged markers when hovering over it:

![PurgeIcons](https://user-images.githubusercontent.com/7410989/182752811-b7988b48-9537-42e3-b342-1029ecb1986b.png)

When clicking on the icon, a dialog similar to the one above will appear, scoped down to whatever item you drilled down into.

## Updating Intro Editor

In the web app, a banner should appear when a new version is available:

![image](https://user-images.githubusercontent.com/7410989/189968268-0d450fc6-63c2-4795-a2dc-06b357911832.png)

If you don't want to upgrade yet, choose when you want to be reminded next (if at all for this version), and 'Ignore for Now'. Otherwise, 'Go to Release' will take you to the latest release. To upgrade, first ensure the application isn't running. From there, the update process will depend on how you installed the application:

* If you are on Windows and downloaded the executable, download the latest .zip release and extract the contents to the same folder that you extracted the previous release, overwriting all contents (your configuration and backup database won't be affected).
* If you downloaded an archive of the source, similarly download the latest zip/tar.gz source and extract it to the same location as the previous release, overwriting all contents. To ensure a clean state, you can first delete everything except the `Backup` folder and `config.json`. After extracting the new release, run `npm install` to pick up any new dependencies/remove any old dependencies.
* If you used `git clone`, you can checkout the latest tag indicated on the release page (replacing `v1.2.4` below with that tag):

      $ git pull
      $ git checkout tags/v1.2.4

  If you want to create a permanent branch for the release:

      $ git pull
      $ git checkout tags/v1.2.4 -b v1.2.4
