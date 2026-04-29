## Image Registration Dialog Box {#t131523 .heading2}

Select the **New** or **Edit** button on the
[Registrations](registrations_dialog_box_image.htm "Registrations Dialog Box (Image)"){#h131520
.jumptemplate target="_self"} dialog box to open the image registration
dialog box. If you select **New**, the dialog box appears with the **New
Image Registration** title; whereas if you select **Edit**, it appears
with the **Edit Image Registration** title. This dialog box lets you
create a new image registration and edit or re-register a saved
registration.

### Dialog Box Options {#dialog-box-options .heading3}

**Control Point grid**

Displays information about the control-point pairs. Information may be
manually entered into the grid. The control-point type, which is either
**Control** or **Check**, is specified in the grid.

**Type**

Select Control or Check by clicking on the **Type** grid cell. A
control-point pair that is of the type **Control** is used in the
calculation of the transformation, and it contributes to the overall RMS
error value. A control- point pair that is of the type **Check** is
saved, but it is not used in the calculation of the transformation or
RMS value.

**Source/Target**

Displays the coordinate of the source and target control points.

**Add Points**

Select to add control points by clicking in the map window. Upon
selection, the dialog box is dismissed, and you can enter any number of
control-point pairs. Upon completion, the image registration dialog box
reappears with the grid populated with coordinates for the selected
locations.

**Edit Source**

Select to edit the image control-point source by clicking on a new
location in the map window. If a row in the control-point grid is
selected, the source value for the selected control point will be edited
first, followed by subsequent control points in the grid. When the last
control point in the grid has been edited, additional edits result in
the addition of new rows with only the source value populated. These new
control points will be of the type **Check**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  You can use **Edit Source** if
you select an image and edit the associated registration. If an image is
not selected, you may change the source points manually, but you cannot
use **Edit Source**.

**Edit Target**

Select to update the image control-point target by clicking on a new
location in the map window. If a row in the control-point grid is
selected, the target value for the selected control point will be edited
first, followed by subsequent control points in the grid. When the last
control point in the grid has been edited, additional edits result in
the addition of new rows with only the target value populated. These new
control points will be of the type **Check**.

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
points used to calculate the registration, or in other words, the
calculated error for all control-point pairs. Calculated error is only
shown when more than three control points have been entered.

**Name**

Enter a name for the registration parameters. When editing an image
registration, the name of the selected registration appears in this text
box.

**Description**

Optional. Enter a description for the registration parameters. When
editing an image registration, the description of the selected
registration appears in this text box.

**Register**

Select to apply the registration to the selected image. The selected
image is only registered if this button is selected. Selecting **Save**
does not apply the registration to the image. This button is enabled
only when an image is selected, and at least three control-point pairs
must be designated as **Control** in the **Type** column.

**Save**

Select to save the current information using the name given in the
**Name** text box without applying the registration.
