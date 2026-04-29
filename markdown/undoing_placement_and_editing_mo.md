#### Undoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage {#t131367 .heading4}

Use **Home \>** **Edit \> Undo** (GeoMedia Professional and GeoMedia
Advantage) to undo modifications made by the placement and editing
commands. **Undo** is disabled until you have used any of the placement
and editing commands to make database changes. Once enabled, **Undo**
remains enabled until you use it to undo all the database changes made
by any preceding placement and editing commands. It will then remain
disabled until you use the
**[Redo](redoing_placement_and_editing_mo.htm "Redoing Placement and Editing Modifications in GeoMedia Professional and GeoMedia Advantage"){#h131368
.jumptemplate target="_self"}** command or execute another placement and
editing command. You can undo changes sequentially only.

When you open the **Edit** menu after you have made a database change,
the text for the **Undo** command on the menu indicates the next
undoable operation (for example, **Undo Move**).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- A single operation consists of one or more database changes, depending
  on the placement or editing command. For example, if you use **Move**
  to move a single feature, Move makes a single database change (the
  change of the geometry of a single feature instance). **Undo** then
  moves the single feature back to its original position. If, however,
  you used **Move** to move several features in a select set, multiple
  database changes would occur (the change of the geometry of every
  feature instance in the select set). In this case, using **Undo** once
  moves all the features back to their original locations.
- The **Undo** buffer can become very large during a long work session
  and thus begin to affect software performance. In such cases, you can
  clear the buffer by turning **Undo** off and on again with the
  **[Placement and
  Editing](placement_and_editing_tab.htm "Placement and Editing Tab"){#h130920
  .jumptemplate target="_self"}** tab of the **Options** dialog box. You
  can also reduce the **Undo** buffer size through the **Placement and
  Editing** tab.
- Certain commands automatically empty the undo buffer: **Edit
  Connection**, **Apply Spatial Filter by View**, **Apply Spatial Filter
  by Area** and **Apply Spatial Filter by Fence** when the **Apply to
  GeoWorkspace** option is selected, **Spatial Filters** when applying a
  filter to a feature that has been modified with **Undo** turned on,
  and **GeoWorkspace Coordinate System**.
- The **Undo** buffer is held for the current session only.
- **Undo** will undo all operations associated with an action. For
  example, if you insert a feature and break a second feature
  automatically, **Undo** will undo the insert and the break.
- If a feature is edited such that it is no longer in the results of a
  query, legend entry or data window, the edit cannot be undone. For
  example, if a feature in a map window is edited or moved so that it is
  no longer within the constraints of an existing spatial filter, the
  edit to that feature cannot be undone. This limitation does not apply
  to delete operations. All delete operations are undoable.
- **Undo** cannot be performed while a placement and editing command is
  active -- you must exit the command prior to performing **Undo**.
- You cannot use **Undo** following a cut or paste operation.
- If autonumber fields are defined for a feature class in an SQL Server
  or Access 2000 warehouse, using the **Undo** and **Redo** commands on
  features from the feature class will cause the autonumber fields to be
  incremented in some cases. The previous autonumber field values will
  not be preserved.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Data Windows](131322.htm){target="_self"}                            |
|                                                                       |
| [What is a Data Window?](what_is_a_data_window.htm){target="_self"}   |
|                                                                       |
| [Creating a Data Window](creating_a_data_window.htm){target="_self"}  |
|                                                                       |
| [Selecting Data in a Data                                             |
| Window](selecting_data_in_a_data_window.htm){target="_self"}          |
|                                                                       |
| [Selecting All Rows in a Data                                         |
| Window](selecting_all_rows_in_a_data_win.htm){target="_self"}         |
|                                                                       |
| [Showing Columns in a Data                                            |
| Window](showing_columns_in_a_data_window.htm){target="_self"}         |
|                                                                       |
| [Hiding Columns in a Data                                             |
| Window](hiding_columns_in_a_data_window.htm){target="_self"}          |
|                                                                       |
| [Promoting Rows in a Data                                             |
| Window](promoting_rows_in_a_data_window.htm){target="_self"}          |
|                                                                       |
| [Sorting Rows in a Data Window in Ascending                           |
| Order](sorting_rows_in_a_data_w00000256.htm){target="_self"}          |
|                                                                       |
| [Sorting Rows in a Data Window in Descending                          |
| Order](sorting_rows_in_a_data_w00000257.htm){target="_self"}          |
|                                                                       |
| [Sorting Rows in a Data Window in Multi-column                        |
| Mode](sorting_rows_datawindow_multicolumn_mode.htm){target="_self"}   |
|                                                                       |
| [Displaying the Statistics of a Column in a Data                      |
| Window](displaying_the_statistics_of_a_c.htm){target="_self"}         |
|                                                                       |
| [Changing the Contents of a Data                                      |
| Window](changing_the_contents_of_a_data_.htm){target="_self"}         |
|                                                                       |
| [Cutting Data Window                                                  |
| Data](cutting_data_window_data.htm){target="_self"}                   |
|                                                                       |
| [Copying a Data Cell or Blocks of Data                                |
| Cells](copying_a_data_cell_or_blocks_of.htm){target="_self"}          |
|                                                                       |
| [Pasting Data Window                                                  |
| Data](pasting_data_window_data.htm){target="_self"}                   |
|                                                                       |
| [Modifying Data Window                                                |
| Properties](modifying_data_window_properties.htm){target="_self"}     |
|                                                                       |
| [Using Hypertext](131372.htm){target="_self"}                         |
+-----------------------------------------------------------------------+
