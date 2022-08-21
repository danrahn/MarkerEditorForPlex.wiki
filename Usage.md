# Using Plex Intro Editor

> ⚠️ It's recommended to always back up your database before making any manual edits.

## Launching the Web App

After following the [installation](installation) and [configuration](configuration) steps, you can launch the
intro editor with `node`. Open a terminal/command prompt window, navigate to the PlexIntroEditor folder, and run `node app.js`:

```
C:\Users\Username\Documents\PlexIntroEditor> node app.js
```


If [`autoOpen`](configuration#autoopen) is enabled, a new browser tab should open. Otherwise, navigate to [host](configuration#host):[port](configuration#port) in your browser. If everything worked correctly, you should see something like the following:


![PlexIntroEditorLanding](https://user-images.githubusercontent.com/7410989/182742348-70304c2e-628e-4f8f-b454-f330e28f3616.png)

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

If [`previewThumbnails`](configuration#previewthumbnails) are enabled and the episode has thumbnails available, there will be two thumbnail images in addition to the main text boxes. Pressing Enter in the text box will refresh the thumbnail. If preview thumbnails are enabled but aren't helpful in your given situation, you can click 'Hide Thumbs' to get rid of them.

> **Note**: Thumbnails are not exact. Plex defaults to thumbnail previews every 2 seconds, so the thumbnail image at 2.001 will be the same as the one at 3.999. Additionally, if Plex's advanced [`GenerateBIFKeyframesOnly`](https://support.plex.tv/articles/201105343-advanced-hidden-server-settings/) setting is enabled (which it is by default), thumbnails may be even more sparse if the video has a longer keyframe interval.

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

## Bulk Shift

Markers can also be shifted in bulk for a given show or season via the 'Shift Markers' bulk action button:

![image](https://user-images.githubusercontent.com/7410989/185811707-7a86842b-a742-4ebf-9634-639d7451b95b.png)

That will open an overlay with several options:

![image](https://user-images.githubusercontent.com/7410989/185811740-006ba13b-0d89-4574-9776-d3442a7fa10f.png)

### Time offset

The amount of time to offset all markers for the show/season. Accepts either millisecond values or mm:ss[.000], just like adding/editing individual markers.

### Apply

This will try to apply the given time shift to all applicable markers. There are several cases where this will fail to apply:
1. When the customization table (see below) isn't showing:
    * There are episodes with multiple markers.
    * The shift results in at least one marker being completely pushed off the start or end of the episode.
2. When the customization table is showing:
    * There are episodes with multiple markers that haven't been addressed in the customization table.
    * There are markers where the shift would cut off the start or end of the marker.
    * The shift results in at least one marker being completely pushed off the start or end of the episode.

If the operation fails and the customization table isn't showing, it will subsequently be displayed.

### Force Apply

This will attempt to force apply the shift to all applicable markers, even if some episodes have multiple markers. However, it will still fail if the shift results in at least one marker being completely pushed off the start or end of the episode. If the customization table is showing, any unchecked markers will also be ignored.

If the operation fails and the customization table isn't showing, it will subsequently be displayed.

### Customize

Selecting this will show a table of all applicable markers, their existing timestamps, and their potential new timestamps. In the ideal case, everything will be green, as there are no conflicts:

![image](https://user-images.githubusercontent.com/7410989/185812038-e82263d6-e6ad-4093-a9c1-c7691978435c.png)

If a shift causes a the start/end of a marker to be cut off, the time will be displayed in yellow:

![image](https://user-images.githubusercontent.com/7410989/185812093-cd3fafd1-d1d2-4849-8b42-97d2c3a50a2c.png)

If a shift causes a marker to be cut off completely, it will be displayed in red, and won't be applied, even if checked:

![image](https://user-images.githubusercontent.com/7410989/185812129-43a30c06-1636-4adb-abe0-a74d7d417ee4.png)

If an episode has multiple markers, the rows will start out yellow and unchecked:

![image](https://user-images.githubusercontent.com/7410989/185812187-e9988f91-d750-4e9a-b986-7831dfa8e73d.png)

Checking one marker in the episode will mark all linked rows that are unchecked in red, indicating the shift won't be applied to them. 'Apply' will not continue until all marker groups are resolved (i.e. at least one marker in the group is checked):

![image](https://user-images.githubusercontent.com/7410989/185812213-a0fc5b1c-c4da-467c-bf4a-ba1f1f452b56.png)


## Marker Breakdown

Another feature of Plex Intro Editor is a high-level breakdown of marker counts in your library. If [`extendedMarkerStats`](configuration#extendedmarkerstats) is enabled, the breakdown should appear quickly. Otherwise, the application will scan all markers in the library to create the breakdown, which may take some time depending on the size of your library. Hovering over a particular segment will tell you the marker count that it represents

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
