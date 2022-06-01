# Quick Reference Tips
* This treeview will always show all the current `Methasoft` sessions that `Methasoft Helper` opened. If you close `Methasoft Helper` and reopen it with `Methasoft` sessions still active, it will not repopulate the treeview with those sessions and will instead be blank.
* Right clicking on a record in the treeview will give you two options: `Show Window` (make this session the foremost window) and `Close Session` (close this instance of `Methasoft`).
* Right clicking in the treeview but not on a record will give you one option: `Close All Sessions`. This option branches out into a further option: `Confirm Close All Session(s)`.
* Double-clicking on a record in the treeview will make that `Methasoft` session the active window.
* The checkboxes do nothing; they are merely visual indicators to see which record is currently selected in the treeview at a glance.

# Overview
This treeview will always show all the current `Methasoft` sessions that `Methasoft Helper` opened. If you close `Methasoft Helper` and reopen it with `Methasoft` sessions still active, it will not repopulate the treeview with those sessions and will instead be blank.

# Extra Features
There are some hidden features in this treeview that can be accessed by right clicking.

If you right click on a record in the treeview, you will have two options:
* `Show Window` - this makes this session the foremost window; it is functionally the same as clicking the [Show Active Database button](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Main-Window#show-active-database-button). `Note: you can also double-click on a record to activate the window as well.`
* `Close Session` - This option will close the selected instance of `Methasoft`.

![Right Click Record in Active Methasoft Sessions](https://user-images.githubusercontent.com/47692711/171340976-035b7699-4fd5-4132-a5d0-ae2e81dccc2b.png)

If you right click in the treeview but not on a record, you will have one option:
* `Close All Sessions ► Confirm Close All Session(s)`

The arrow is to illustrate that this is a two step process - the first option has an arrow to the right and pops out the actual "close all sessions" command. This is to help prevent logging out of all your active sessions of `Methasoft` by mistake.

![Right Click in Active Methasoft Sessions Not on Record](https://user-images.githubusercontent.com/47692711/171340989-bf5aaed5-4f3a-48fc-8c94-ec77f982d009.png)

# Checkboxes
Currently the checkboxes don't do anything - they are merely visual indicators to see which record is currently selected in the treeview at a glance. As you select different options in the treeview, the checkbox will "follow" the selected item. Note that you can't select more than one item in a treeview; drag selecting, `Ctrl+A`, and shift clicking do not work.

You _can_ currently check all the boxes manually, but this has no performance effect. All the commands that impact one database do not look at the checkbox to activate, they simply use the selected entry. Additionally, the extra selected checkboxes would go away as soon as you made a different selection, either by clicking on it or by navigating up and down the treeview with the arrow keys.