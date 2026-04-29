#### Registering Vector Data in GeoMedia Professional {#t131666 .heading4}

Use **Vector Registration** (GeoMedia Professional) to fit incorrectly
positioned vector data to its true position on the ground. Vector data
is not always positioned correctly in relation to its real-world
location. This often occurs with data imported from other sources where
no coordinate system was defined. **Vector Registration** lets you
define a new registration using control-point pairs that match locations
on the inaccurate feature class to their correct locations on the
ground. You can choose to review the registration to ensure that the
results of the registration are satisfactory, and you can edit
individual control points if necessary. Once you have an accurate
registration, you can then apply it to one or more feature classes or
queries (one at a time) by choosing a feature class into which it will
be output.\
 \
![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}For this command to work properly,
the features being transformed must have a coordinate system defined. If
you are using ArcView or MapInfo as a data source, you must specify in
an .INI file a coordinate system file that matches the coordinate system
the features were originally collected in.

To Register Source Data

1.  Select the feature class or query to be transformed (the source
    feature), and display the features in a map window by using **[Add
    Legend
    Entries](adding_a_legend_entry.htm "Adding a Legend Entry"){#h131061
    .jumptemplate target="_self"}**.

2.  Select the target feature class from a read-write warehouse
    connection, and display the target features in a different map
    window.

3.  Select **Toolbox \> Tools \> Vector Registration**.

4.  On the
    **[Registrations](registrations_dialog_box_vector.htm "Registrations Dialog Box (Vector)"){#h131667
    .jumptemplate target="_self"}** dialog box, select an existing
    registration and click **Transform**. Go to Step 8.

    OR

    Click **New** to create a new registration. (You can also edit an
    existing registration by clicking **Edit** and editing the existing
    control-point pairs.)

5.  Choose either Affine or Helmert as the transformation model from the
    drop-down list.

6.  Click **Add Points** on the **[New Vector
    Registration](newedit_vector_registration_dial.htm "New/Edit Vector Registration Dialog Box"){#h131669
    .jumptemplate target="_self"}** dialog box.

7.  Choose pairs of corresponding points, one from the source features
    and one from the corresponding location on the target until you at
    least meet the minimum for the chosen transformation model (three
    control-point pairs are the minimum required for the Affine
    transformation model, while only two pairs are the minimum for
    Helmert).

8.  After adding or editing control-point pairs, click **Transform** to
    open the **[Vector
    Transformation](vector_transformation_dialog_box.htm "Vector Transformation Dialog Box"){#h131671
    .jumptemplate target="_self"}** dialog box.

9.  Select the feature class or query to transform from the **Transform
    features in** drop-down list.

10. Click the **Review (view only)** option and then **Apply** to review
    the results without applying them to the target warehouse.

    OR

    In the **Feature class** drop-down list, select an existing output
    feature class, or enter the name for a new feature class, and enter
    an optional description.

11. Select the map window in which the results will be displayed.

12. Press ESC to exit review and to return to the **Vector
    Transformation** dialog box.

13. Select the **Feature class** option to output the results as a
    feature class in the target warehouse.

14. Select the output warehouse connection.

15. Click **Apply** to apply the transformation and to display the
    feature class name in the legend of the window containing the target
    features.

    OR

    If **Review** was chosen, the dialog dismisses so that the results
    of the transformation can be viewed.

16. If **Review** was chosen, press ESC to end the review and return to
    the dialog box.

17. Repeat Steps 7 through 17 until you are finished.

18. Click **Close**.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The Affine and Helmert transformations are available. The Affine
  transformation requires a minimum of three control-point pairs, while
  the Helmert requires a minimum of two control-point pairs.
- The residual value, which is the difference between the transformed
  source point and its corresponding target point, for each point pair
  is displayed whenever the number of control points meets or exceeds
  the minimum number for the chosen transformation.
- An RMS error value for the set of control points is displayed when the
  number of control points meets or exceeds the minimum number for the
  transformation.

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
| [Registering an Image in GeoMedia                                     |
| Professional](registering_an_image.htm){target="_self"}               |
+-----------------------------------------------------------------------+
