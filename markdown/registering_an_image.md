#### Registering an Image in GeoMedia Professional {#t131519 .heading4}

Use **Image Registration** (GeoMedia Professional) to register an image
that has been inserted into the GeoWorkspace by creating a new
registration or by applying an existing registration. An image can also
be re-registered by editing the registration originally used to register
the image. You can edit a saved registration, save a report of the
selected image registration to a text file, or delete selected image
registrations.

To Register an Image by Creating New Registration

1.  Select an image.

2.  Select **Raster \> Utilities \> Image Registration**.

3.  On the
    **[Registrations](registrations_dialog_box_image.htm "Registrations Dialog Box (Image)"){#h131520
    .jumptemplate target="_self"}** dialog box, click **New**.

4.  Click **Add Points** on the **New Image Registration** dialog box.

    The dialog box is dismissed, and you are prompted to enter source
    control-point 1.

5.  Click in the map window to place the first source control point (on
    the image).

6.  Click in the map window to place the first target control point (on
    the map).

7.  Continue placing control-point pairs as necessary; then double click
    to end.

    The **New Image Registration** dialog box appears with the
    control-point grid populated for each control point pair that you
    created.

8.  Enter a name for the registration.

9.  Enter a description for the registration.

10. Click **Register** to register the image.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When you have added more than
three control points, the calculated error for the pairs is given on the
**New Image Registration** dialog box. If the calculated error is
unacceptable, you may remove pairs by selecting the row and then
**Delete**, changing the type from **Control** to **Check** by clicking
in the **Type** field of the row, or by selecting the row and then
**Edit source** or **Edit target**, depending on the point you want to
change.

To Register an Image by Applying an Existing Registration

1.  Select an image.

2.  Select **Raster \> Utilities \> Image Registration**.

3.  Select an existing registration.

4.  Click **Register**.

    The selected image is registered using the saved registration, and
    the dialog box is dismissed.

``` preformatted-small
```

To Edit a Saved Image Registration

1.  Select the appropriate image so you can edit the source control
    points.

2.  Select **Raster \> Utilities \> Image Registration**.

3.  Select the saved registration to be edited.

4.  Click **Edit**.

5.  Select the row to be edited in the control-point grid.

6.  Click **Edit Source or Edit Target.**

7.  Click in the map window to define a new point for the first source
    or target control point.

8.  Continue editing source and target control points as necessary; then
    double click to end.

    The values for the controls points are updated on the **Edit Image
    Registration** dialog box, and the Residual error and RMS error are
    updated.

9.  To add control points to the registration, click **Add Points**.

10. Click in the map window to define new control points; then double
    click to end.

11. To delete a row in the registration, select a row in the
    control-point grid and click **Delete**.

12. To append a new row to the registration, click **Append**.

13. Add values for the new control point manually or by clicking **Edit
    Source** or **Edit Target**.

14. Click **Save** to save the changes to the registration. (**Save**
    does not affect the selected image.)

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Precision key-in may be used to enter the new location for a selected
  control point.
- Control points may be edited by clicking directly in the control-point
  grid and adding the appropriate parameters.
- An image will only be affected by a registration if the **Register**
  button is selected when the image is in the select set.

To Re-register an Image by Editing the Registration

1.  Select the image to be re-registered.
2.  Select **Raster \> Utilities \> Image Registration**.
3.  Select the correct saved registration that was originally used to
    register the image.
4.  Click **Edit**.
5.  Modify the controls point coordinates through the dialog box or by
    selecting new points in the map window.
6.  Click **Register**.

``` preformatted-small
```

To Report on an Image Registration

1.  Select **Raster \> Utilities \> Image Registration**.
2.  Select a saved registration.
3.  Click **Report**.
4.  Enter a filename and location for the report file.
5.  Click **Save**.

``` preformatted-small
```

To Delete a Registration

1.  Select **Raster \> Utilities \> Image Registration**.
2.  Select one or more saved registrations.
3.  Click **Delete**.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Registering Data and Digitizing Features in GeoMedia Professional    |
| and GeoMedia Advantage](131658.htm){target="_self"}                   |
|                                                                       |
| [Creating, Editing, Deleting, and Reporting on a Digitizer Setup in   |
| GeoMedia Professional and GeoMedia                                    |
| Advantage](creating_editing_deleting_and_re.htm){target="_self"}      |
|                                                                       |
| [Setting the Digitizer Mode in GeoMedia Professional and GeoMedia     |
| Advantage](setting_the_digitizer_mode.htm){target="_self"}            |
|                                                                       |
| [Registering Vector Data in GeoMedia                                  |
| Professional](registering_vector_data.htm){target="_self"}            |
+-----------------------------------------------------------------------+
