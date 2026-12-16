# Detached Mode

It's strongly recommended to shut down Plex Media Server while editing markers, since both Plex and Marker Editor write to the same database. Detached Mode lets you keep Plex running while you work: Marker Editor disconnects from Plex's database and works on a copy of it, and your edits are queued up instead of being written to Plex. When you're done, you shut down PMS once, review everything you changed, and apply it all at once (or throw it away).

> ⚠️ As always, back up your Plex database before committing changes.

## Starting Detached Mode

Open the Detached Mode dialog from either:

* The main [settings dialog](usage#settings-dialog) (the cog next to the title), or
* A library's 'More...' menu in [Section Options](usage#library-wide-options).

Click 'Enter Detached Mode'. Marker Editor copies Plex's database into its own `Backup/Detached` folder, and switches to the copy. Reload the page when asked, and keep editing as usual: adding, editing, deleting, bulk actions, imports, and purged marker restores all work, but are only staged.

The session is saved to disk, so it survives restarting Marker Editor. While Detached Mode is active:

* The status indicator in the dialog shows that Detached Mode is active.
* [Pausing](usage#pause-server) the server isn't available, and [auto-suspend](configuration#auto-suspend) is turned off, since Marker Editor is already disconnected from Plex's database.
* The database path can't be changed in Server Settings.

## Reviewing Your Changes

The Detached Mode dialog summarizes the session:

* **Touched Items**: The movies and episodes you've changed.
* **Pending Changes**: Every marker change that will be applied when you commit, split into markers deleted, inserted, and updated. Each pending change can be undone individually with its 'Undo' button.

Click 'Show Preview' to compare your changes against Plex's current database. This reads the live database (so Plex can still be running), and shows:

* **Changed Outside of Detached Mode**: Items you changed whose markers also changed in Plex's database after you started, most likely because Plex analyzed them. Choose how to handle these items when committing:
    * **Keep their other changes, and apply mine on top** (merge): Plex's changes to other markers are kept, and your changes are applied on top of them.
    * **Replace their markers with mine** (overwrite): The item's markers are replaced with the ones from your session.
* **Potential ID Remaps**: Newly added markers whose IDs may change when they're written to Plex's database. The timestamps and types aren't affected.

Click 'Refresh Preview' to update it after making more changes.

## Committing or Discarding

When you're done:

1. Shut down Plex Media Server.
2. Open the Detached Mode dialog, and review the pending changes and conflicts.
3. Click 'Commit' to write all pending changes to Plex's database, or 'Discard' to throw them away. Discarding can't be undone, so it needs a second click to confirm (unless there's nothing pending).
4. Reload the page to continue editing against Plex's database, and restart Plex.

If a commit fails partway through, none of the changes are applied, and the session stays active so you can try again.
