## General Tab (Output to Feature Classes) {#t131498 .heading2}

Select **Manage Data \> Outputs and Exports \>** [Output to Feature
Classes](outputting_feature_data_to_warehouses.htm "Outputting Feature Data to Warehouses"){#h131493
.jumptemplate target="_self"} to open the **Output to Feature Classes**
dialog and access this tab. The rows are populated in the order of
presentation on the General tab.

Tab Options

**Source features to output** - Check the boxes for those sets of
features to be output to the target connection and to be added to the
**Advanced** tab. To remove an item from output and from the
**Advanced** tab, uncheck it.

With the first Source features that you check, the 'SchemaUpdatable'
property of the target connection is checked. If false, then a warning
opens indicating that the selected target connection does not support
\'New\' Output Mode. The warning is not shown for the subsequent feature
selections. If you have modified the advanced settings for the entry, a
warning tells you that the modifications will not be saved and you must
confirm.

**Target connection** - Select a read-write connection to output the
data to. The list contains all the open connections. The last read-write
connection from the available open read-write connections is the default
target connection. If you modify this setting after changing the default
values in the grid on the **Advanced** tab, a warning tells you that the
modification will not be saved and you must confirm to continue.

**Display target feature classes in map window** - Adds a new legend
entry to the active map window for each selected feature class.
