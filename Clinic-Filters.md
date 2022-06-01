![image](https://user-images.githubusercontent.com/47692711/171323338-24ba9d30-ce62-4ddd-b78d-c7771176706b.png)

# Quick Reference Tips
* You can find the filters pane by extending the width of the `Methasoft Helper window`. You can hide the filters pane either by manually reducing the width or by pressing the `Hide button` on the `Clinic Filters tab` (which will reduce the width of the window for you).
* Some items at the top of the listviews in the `Filters tab` appear blank - this represents databases that don't have that property. An example would be one of the `Corporate Dashboards` - they don't belong to any particular state so the `State listview` begins with a checkbox next to a blank line.
* You can further refine your filter after applying the selections from the `Filters tab`. Simply check or uncheck the desired databases and press the `Apply button`.
* The `Open All Checked Clinics button` will do just that - launch an instance of `Methasoft` for each database you have selected. **`There is currently no additional warning if you attempt to open all ~200 databases, so use with caution.`**
## Keyboard Commands
* If you double-click on an item in a filter listview, it will select only that item and uncheck the rest (this only works for the listviews on the `Filters tab` and not on the `Clinic Filters tab`). Double-clicking in a listview but not on a specific entry will check all items in that listview (this works on all listviews).
* Pressing the `Spacebar` on an item toggles it's checkbox, changing it from checked to unchecked and vice versa. If you have multiple items selected, it will toggle each one independently.
* You can also use the `Ctrl+C` and `Ctrl+U` keyboard shortcuts check and uncheck items en masse. If you have multiple items selected, this will check or uncheck them all at once.
* You can select all items in a listview by pressing `Ctrl+A`.


# Overview

You can filter the list of databases that appear in the `Clinic dropdown` by extending the width of the main `Methasoft Helper window`. This will reveal two tabs that let you customize your filters.

## Filters Tab

The second tab is actually where we should start; it contains six categories to choose from:
* M2M/Legacy
* Type - Options include Live, Dashboard, Closed, Sandbox, etc.
* Version - The version number Methasoft for that database.
* Zone - Large area of clinics defined geographically.
* Region - A subset of Zones.
* State - A subset of Regions and the physical US State the clinic resides in.

These filters work together to remove anything that doesn't meet _every requirement_ on the list. For example, to show just `Live` databases in `Florida`, you can uncheck everything except `Live` in the `Type listview`, and uncheck everything except for `Florida` in the `State listview`. You should leave everything else checked, otherwise you may end up filtering everything out and ending up with an empty `Clinic dropdown`.

## Clinic Filters Tab

When you hit the `Apply Filters button`, `Methasoft Helper` will apply your filters to the `Clinic dropdown` and jump to the `Clinic Filters tab`. You will see that only the databases that met _all of your criteria_ on the previous tab are selected. You can also sort this data by clicking on the headers.

![2022-05-31 23_39_59-Methasoft Helper](https://user-images.githubusercontent.com/47692711/171323069-32df9524-8646-4918-8e7f-3da1da2c45da.png)

You can continue to refine your filters by individually checking and uncheck any databases you want to include or remove. When done, pressing the `Apply button` will update the `Clinic dropdown`. This allows you to create a broad filter on the `Filters tab` and then manually refine your filters for very specific criteria on the `Clinic Filters tab`.

There is also a button called `Open All Checked Clinics` - this button will do exactly that and open every database that is checked on the `Clinic Filters tab`. `**There is currently no warning if you try opining all ~200 databases, so use this option with caution.**`

## Hiding the Filters

To hide the filters pane after selecting your settings, you can either reduce the width of the window manually or by pressing the `Hide button` (which will reduce the width for you.

