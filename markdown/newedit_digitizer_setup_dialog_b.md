## New/Edit Digitizer Setup Dialog Box {#t131663 .heading2}

Select the **New** or **Edit** button on the
**[Registrations](registrations_dialog_box_digitiz.htm "Registrations Dialog Box (Digitizer Setup)"){#h131660
.jumptemplate target="_self"}** dialog box to open the digitizer setup
dialog box (GeoMedia Professional and GeoMedia Advantage). If you select
**New**, the dialog box appears with the **New Digitizer Setup** title;
whereas if you select **Edit**, it appears with the **Edit Digitizer
Setup** title. This dialog box lets you create or edit the control-point
pairs used in digitizer setups.

### Dialog Box Options {#dialog-box-options .heading3}

**Control-points grid**

Displays information about the control-point pairs.

**Type**

Select **Control** or **Check** by clicking on the **Type** grid cell. A
control-point pair that is of the type **Control** is used in the
calculation of the registration, and it contributes to the overall RMS
error value. A control-point pair that is of the type **Check** is
saved, but it is not used in the calculation of the registration or RMS
value.

**Source Tablet X**

Displays the X coordinate of the digitizer control point. Values cannot
be entered directly into this field.

**Source Tablet Y**

Displays the Y coordinate of the digitizer control point. Values cannot
be entered directly into this field.

**Target**

Displays the coordinates of the real-world location for the
corresponding digitizer control points. Values can be edited or entered
directly into these fields.

**Residuals**

Displays the residual value, which is the difference between the
registered tablet point and its corresponding target point. (This is a
read-only field.) Residuals are calculated only when at least three
control-point pairs have been entered.

**Add Points**

Select to add control-point pairs by clicking on the digitizer for the
digitizer points and on a map window for the real-world coordinates.
Upon selection, the dialog is dismissed and you can enter any number of
control-point pairs. Double click to complete, and the digitizer setup
dialog box reappears with the grid populated with coordinates for the
selected locations.

**Edit Source**

Select to edit the digitizer control-point source value by clicking on a
new location on the digitizer. If a row in the control-points grid is
selected, the source value for the selected control point will be edited
first, followed by subsequent control points in the grid. When the last
control point in the grid has been edited, additional edits result in
the addition of new rows with only the source value populated. These
control points will be of the type **Check**. You can also use this to
collect all points from the digitizer before collecting target points;
then use **Edit Target** to enter target points for each source point.

**Edit Target**

Select to update the map control-point target by clicking on a new
location in the map window. If a row in the control-points grid is
selected, the target value for the selected control point will be edited
first, followed by subsequent control points in the grid. When the last
control point in the grid has been edited, additional edits result in
the addition of new rows with only the target value populated. These
control points will be of the type **Check**. You can also use this to
collect all target point before collecting source points; then use
**Edit Source** to enter source points for each target point.

**Append**

Select to insert a new row into the control-points grid. The row is
added at the end of the grid, regardless of the position of the selected
row. All values are 0 and the type is **Check**. This option is useful
if you want to type target points into the grid. Use **Append** to add
one row for each control point to be entered.

**Delete**

Select to delete a row. The selected row is indicated by the arrow
symbol in the left-most column of the grid. Rows may be selected by
clicking the row button. Upon deletion of a row, the setup is
recalculated.

**RMS error**

Displays the root mean square and unit of the residuals for the control
points used to calculate the registration, or in other words, the
calculated error for all control-point pairs. Calculated error is only
shown when three or more control-point pairs have been entered.

**Name**

Enter a name for the digitizer setup parameters. When editing a
digitizer setup, the name of the selected setup appears in this text
box.

**Description**

Optional. Enter a description for the setup parameters. When editing a
digitizer setup, the description of the selected setup appears in this
text box.

**Register**

Select to apply the digitizer setup. This button is enabled only when at
least three control-point pairs have been entered in the grid.

**Save**

Select to save the current information using the name given in the
**Name** text box without applying the digitizer setup.
