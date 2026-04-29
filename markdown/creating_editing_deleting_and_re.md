#### Creating, Editing, Deleting, and Reporting on a Digitizer Setup in GeoMedia Professional and GeoMedia Advantage {#t131659 .heading4}

To digitize from a paper map, you must first register the paper map to
the real-world coordinates in the map view by using at least three
points on the map. Use **Digitizer Setup** (GeoMedia Professional and
GeoMedia Advantage) to configure the software to receive input from a
digitizing device for creating and editing features. You can also use
**Digitizer Setup** to edit, delete, and report on previously saved
digitizer setups. To set up a digitizer, you create control-point pairs
and register a digitizer to a map view.\
 \
**Before Using this Command**\
 \
After installing the driver software, use the WinTab manager setup
program to configure the buttons on your digitizer puck. One puck button
should be configured to perform a left mouse click to digitize points
and vertices; another button should be configured to perform a left
double-click to finish digitizing line or polygon features. You may also
want to configure a button to perform a right click so you can access
context menus. How this is configured depends on the digitizer you are
using.\
 

To Create a New Digitizer Setup by Entering Tablet/Map Control-Point
Pairs

1.  Attach the paper map to the digitizer.

2.  Select **Toolbox \> Tools \> Digitizer Setup \> Digitizer Setup**.

3.  Click **New** on the
    **[Registrations](registrations_dialog_box_digitiz.htm "Registrations Dialog Box (Digitizer Setup)"){#h131660
    .jumptemplate target="_self"}** dialog box.

4.  Click **Add Points** on the **[New Digitizer
    Setup](newedit_digitizer_setup_dialog_b.htm "New/Edit Digitizer Setup Dialog Box"){#h131662
    .jumptemplate target="_self"}** dialog box.

    The dialog box is dismissed, and you are prompted to enter digitizer
    control-point 1.

5.  Click on the digitizing table to place the first digitizer source
    control point.

6.  Click in the map window to place the first map target control point.

7.  Continue placing digitizer control-point pairs until at least three
    pairs have been entered.

8.  Press the mouse key assigned to the Left Double Click action to
    complete the source point placement.

    The **New Digitizer Setup** dialog box appears with the
    control-points grid populated for each control-point pair that you
    created.

9.  Type a name for the digitizer setup.

10. Type a description for the digitizer setup. (Optional)

11. Click **Register** to apply the digitizer setup.

12. Begin digitizing.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Collect control-point pairs through the **Add Points**, **Edit
  Source**, or **Edit Target** options on the **New Digitizer Setup**
  dialog box by entering the coordinate values directly into the
  control-points grid or by typing the coordinate values in the
  **[Precision
  Coordinates](precision_coordinates_dockable_c.htm "Precision Coordinates Dockable Control"){#h130841
  .jumptemplate target="_self"}** dockable control.
- When you have added three or more control points, the calculated error
  for the pairs is given on the **New Digitizer Setup** dialog box. If
  the calculated error is unacceptable, you may remove pairs with high
  error from the calculation by clicking **Type** and removing the pair
  from the transformation calculation, or by editing the control-point
  pairs using **Edit**.
- You can use SmartSnap to snap to existing geometries when
  interactively placing control points in a map window.
- **Digitizer Setup** uses the Affine transformation.

###  {#section .heading3}

To Create a New Digitizer Setup by Entering All Source Points First

1.  Select **Toolbox \> Tools \> Digitizer Setup \> Digitizer Setup**.

2.  Click **New** on the
    **[Registrations](registrations_dialog_box_digitiz.htm "Registrations Dialog Box (Digitizer Setup)"){#h131660_2
    .jumptemplate target="_self"}** dialog box.

3.  Click **Edit Source**.

4.  Click at an appropriate point on the digitizer tablet to place the
    first digitizer control point.

5.  Click on the next appropriate point on the digitizer tablet to place
    the second digitizer control point.

6.  Continue placing points until you have entered them all; then press
    the mouse key assigned to the Left Double Click action to complete
    the source point placement.

7.  Type the corresponding map control points directly into the control
    point grid on the **[New Digitizer
    Setup](newedit_digitizer_setup_dialog_b.htm "New/Edit Digitizer Setup Dialog Box"){#h131662_2
    .jumptemplate target="_self"}** dialog box.

8.  Check the automatically calculated error in the **Residuals** field
    after entering at least three control-point pairs. If it is not
    acceptable, examine the error for individual control-point pairs.

9.  Remove pairs with a high error from the calculation by selecting the
    pair and clicking **Delete**.

    -OR-

    Click the **Type** field to change the control point pair type to a
    **Check** point.

10. Type an appropriate name and optional description for the new
    digitizer setup.

11. Click **Register** to save and to apply the digitizer setup.

###  {#section-1 .heading3}

To Edit a Digitizer Setup

1.  Select **Toolbox \> Tools \> Digitizer Setup \> Digitizer Setup**.

2.  Select the saved setup to be edited.

3.  Click **Edit**.

4.  Select the row to be edited in the control-points grid.

5.  Click **Edit Source**.

6.  Click on the digitizing tablet to define a new point for the tablet
    control point; then double click to end.

7.  Press the mouse key assigned to the Left Double Click action to
    complete source point placement.

    The **Edit Digitizer Setup** dialog box appears with the
    control-points grid updated to reflect the new location.

8.  Select the map control point in the grid, and click **Edit Target**.

9.  Click in the map window to create a new point for the target map
    control point.

10. Press the mouse key assigned to the Left Double Click action to
    complete target point placement.

    The **Edit Digitizer Setup** dialog box appears with the
    control-points grid updated to reflect the new location.

11. Continue editing source and target control points as necessary.

12. Click **Save** to save the changes to the digitizer setup.

###  {#section-2 .heading3}

To Report on a Digitizer Setup

1.  Select **Toolbox \> Tools \> Digitizer Setup \> Digitizer Setup**.
2.  Select the saved digitizer setup that you want to save a report on.
3.  Click **Report**.
4.  Enter a filename and location for the report file.
5.  Click **OK**.

###  {#section-3 .heading3}

To Delete a Digitizer Setup

1.  Select **Toolbox \> Tools \> Digitizer Setup \> Digitizer Setup**.
2.  Select the saved digitizer setup that you want to delete.
3.  Click **Delete**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Registering Data and Digitizing Features in GeoMedia Professional    |
| and GeoMedia Advantage](131658.htm){target="_self"}                   |
|                                                                       |
| [Setting the Digitizer Mode in GeoMedia Professional and GeoMedia     |
| Advantage](setting_the_digitizer_mode.htm){target="_self"}            |
|                                                                       |
| [Registering Vector Data in GeoMedia                                  |
| Professional](registering_vector_data.htm){target="_self"}            |
|                                                                       |
| [Registering an Image in GeoMedia                                     |
| Professional](registering_an_image.htm){target="_self"}               |
+-----------------------------------------------------------------------+
