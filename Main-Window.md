![image](https://user-images.githubusercontent.com/47692711/171331297-39f2dbdd-0144-48e3-8ab8-2e5237bbc9ff.png)

# Quick Reference Tips
* The `Autoadvance to Next Clinic after Login checkbox` will move the `Clinic dropdown` down by one entry after pressing the `Login button`. This makes it easy to go from database to database without having to manually increment it to the next one each time. You can set the default state at launch in the [Helper.ini file](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Helper.ini-File).
* The `Username edit` and `Password edit` fields, if filled, will automatically enter those values into each instance of `Methasoft` that opens. These can be set to a default in the [Helper.ini file](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Helper.ini-File).
* The Clinic dropdown is the default control, which means as soon as Methasoft Helper is launched, you can immediately start typing the name of a database and it will begin to navigate to that entry.
* Additionally, the `Login button` is the default for when the user presses the `Enter key`. This means you can type the name of a database and then press `Enter` when it is correct and that will trigger the `Login button`.
* The Active Methasoft Sessions treeview will keep a list of all instances of Methasoft launched by Methasoft Helper. When an instance is closed, it will be removed from the list. See the [Active Methasoft Sessions Treeview](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Active-Methasoft-Sessions-Treeview) page for more features.
* The `Show Active Database button` will make the selected database in the treeview the foremost window.
* Attempting to login to a database that already has an existing session will also make that `Methasoft` instance the foremost window instead of attempting to login again.
* Resizing Methasoft Helper by making it wider will reveal the filter pane, which you can learn more about [here](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Clinic-Dropdown-Filters).

# Overview
This is the main window in `Methasoft Helper`, and it is where the user will select and login to specific `Methasoft` databases.

## Controls

### Clinic Dropdown
This is where the user selects the database they wish to login to. This list is always alphabetized and will let you type to search.

### Progress Bar
The thin, blue progress bar that spans the area underneath the Clinic dropdown shows the percentage of the list you're currently at. This can be helpful to show how much you've completed if you're progressing through a series of databases as you complete projects.

### Autoadvance to Next Clinic after Login
This checkbox will automatically move the `Clinic dropdown` down by one entry after pressing the `Login button`. This makes it easy to go from database to database without having to manually increment it to the next one each time. You can set the default state at launch in the [Helper.ini file](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Helper.ini-File).

### Username & Password
Here is where the user can type their Methasoft username and password. The username is always in all-caps for readability, and the password is protected such that you will not be able to read or copy it once it is typed.

It is recommended that you have the same password for all instances of Methasoft so that you can keep Methasoft Helper open while you work and be able to login to every database as needed.

### Change Methasoft password on Login
This will check the Change Password checkbox on the Methasoft login so that it will prompt you to update it. `Note: It currently does not work in the current version of Methasoft Helper and does nothing.`

### Login & Exit Buttons
The `Login button` will open the selected database on the `Clinic dropdown`, and `Exit` will close `Methasoft Helper`. `Login` is the default button in `Methasoft Helper`, so typically pressing enter, such as after typing in the name of the database you want to login to, will activate the `Login button` as if you clicked it with the mouse.

Attempting to login to a database that already has an existing session will also make that `Methasoft` instance the foremost window instead of starting a new session. This is helpful because you can only run one instance of a database on one computer at a time, and `Methasoft` will close itself it determines you are trying to do this.

### Active Methasoft Sessions Tab
This tab contains a treeview of all active sessions currently opened with Methasoft Helper. If you close a session of Methasoft (or it crashes), then this list will update accordingly. See the [Active Methasoft Sessions Treeview](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Active-Methasoft-Sessions-Treeview) page to learn more.

### Show Active Database Button
This will make the selected database in the treeview "activate" and become the foremost window. This happens even if the window is minimized, and is helpful if you have multiple instances of Methasoft open and want to quickly find the correct one.

### Statusbar
The `Statusbar` shows helpful information as to what `Methasoft Helper` is currently doing. At the moment the information provided is sparse, but will improve in future versions.

## Additional Features
Resizing Methasoft Helper by making it wider will reveal the filter pane, which you can learn more about [here](https://github.com/JoshuaCMcMahon/Methasoft-Helper-Revised/wiki/Clinic-Dropdown-Filters).