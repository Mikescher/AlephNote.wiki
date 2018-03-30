When you first start AlephNote you have to configure a few basic settings:

![](https://raw.githubusercontent.com/Mikescher/AlephNote/master/docs/startup.png)  

First you need to configure a remote provider. This is the service that stores your notes.  
 - SimpleNote and StandardNotes are normal online services.
 - NextcloudNotes is a addon for [Nextcloud](https://apps.nextcloud.com/apps/notes)/[ownCloud](https://github.com/owncloud/notes) for your selfhosted cloud.
 - With Filesystem your notes are stored as textfiles on your hard-drive
 - And with "No Remote" the notes only exist inside of AlephNote

If you choose "Filesystem" or "No Remote" as the note storage I recommend to either set up a [[git backup|History-with-git]] or another kind of backup to prevent accidental data-loss.

After you click <kbd>**Synchronize**</kbd> AlephNote will do a initial synchronization (= downloading existing notes) and (if the synchronization was successful) you can click <kbd>**OK**</kbd> and the assistant is finished.

## Settings

All of AlephNotes settings can be accessed via the menu <kbd>Edit</kbd> -> <kbd>Settings</kbd>. You should take a look at all the options and change them to your preferences.

Some important ones are

 - Autostart with windows
 - The theme
 - Initial window position & minimize behaviour
 - Sidebar order and display style
 - [[Shortcuts|Hotkeys]]

You can always (if it exists) click on the blue question mark to get an explanation to a config option.