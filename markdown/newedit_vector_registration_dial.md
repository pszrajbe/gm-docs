## New/Edit Vector Registration Dialog Box {#t131670 .heading2}

Select the **New** or **Edit** button on the
**[Registrations](registrations_dialog_box_vector.htm "Registrations Dialog Box (Vector)"){#h131667
.jumptemplate target="_self"}** dialog box to open the vector
registration dialog box. If you select **New**, the dialog box appears
with the **New Vector Registration** title; whereas if you select
**Edit**, it appears with the **Edit Vector Registration** title. This
dialog box lets you create a new vector registration or edit a saved
registration.

### Dialog Box Options {#dialog-box-options .heading3}

**Control Point grid**

Displays information about the control-point pairs.

**Type**

Select Control or Check by clicking on the **Type** grid cell. A
control-point pair that is of the type Control is used in the
calculation of the transformation, and it contributes to the overall RMS
error value. A control-point pair that is of the type Check is saved,
but it is not used in the calculation of the transformation or RMS
value.

**Source/Target**

Displays the coordinate of the source and target control points.

**Residuals**

Displays the residual value, which is the difference between the
transformed source point and its corresponding target point.

**Add Points**

Select to add control points by clicking in the map window. Upon
selection, the dialog box is dismissed, and you can enter any number of
control-point pairs. Upon completion, the vector registration dialog
reappears with the grid populated with coordinates for the selected
locations.

**Edit Source**

Select to edit the control-point source by clicking on a new location in
the map window. If a row in the control-point grid is selected, the
source value for the selected control point will be edited first,
followed by subsequent control points in the grid. When the last control
point in the grid has been edited, additional edits result in the
addition of new rows with the source value populated. These control
points will be of the type **Check**.

**Edit Target**

Select to update the control-point target by clicking on a new location
in the map window. If a row in the control-point grid is selected, the
target value for the selected control point will be edited first,
followed by subsequent control points in the grid. When the last control
point in the grid has been edited, additional edits result in the
addition of new rows with the target value populated. These control
points will be of the type **Check**.

**Append**

Select to append a new row into the control-point grid. The row is added
at the end of the grid, regardless of the position of the selected row.
All values are 0 and the type is **Check**.

**Delete**

Select to delete a row. The selected row is indicated by the arrow
symbol in the left-most column of the grid. Rows may be selected by
clicking the row button. Upon deletion of a row, the registration is
recalculated.

**RMS error**

Displays the root mean square and unit of the residuals for the control
points used to calculate the transformation, or in other words, the
calculated error for all control-point pairs. Calculated error is only
shown when the minimum control points for the selected transformation
have been entered.

**Name**

Enter a name for the registration parameters. When editing a vector
registration, the name of the selected registration appears in this text
box.

**Transformation Model**

Select the mathematical model to be used in applying the transformation.
You may select either Affine or Helmert. The Affine transformation
requires a minimum of three control-point pairs, while the Helmert
transformation requires a minimum of two.

**Description**

Optional. Enter a description for the registration parameters. When
editing a vector registration, the description of the selected
registration appears in this text box.

**Transform**

Select to open the **[Vector
Transformation](vector_transformation_dialog_box.htm "Vector Transformation Dialog Box"){#h131671
.jumptemplate target="_self"}** dialog box, which allows you to specify
the source feature class or query to be transformed, the map window in
which the transformation results will be displayed, and the output type.

**Save**

Select to save the current information using the name given in the
**Name** text box without applying the registration.
