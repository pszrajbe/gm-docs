### Analyzing Geometry {#t131786 .heading3}

Use **Analyze Geometry** to calculate geometric statistics for each
feature instance of a selected feature class or query and to find small
areas and short lines. The statistics available depend on the type of
feature chosen for analysis.  The results of the calculation are output
to a new query or appended to an existing query, which may be displayed
in a map and/or data window. The output query set will contain all of
the fields from the input feature class or query, plus additional fields
for each appropriate geometry statistic that is selected on the dialog
box.

### To Generate Geometric Statistics {#to-generate-geometric-statistics .heading3}

1.  Select **Analysis \> Analytical \> Analyze Geometry**.

    The **[Analyze
    Geometry](analyze_geometry_dialog_box.htm "Analyze Geometry Dialog Box"){#h131724
    .jumptemplate target="_self"}** dialog box opens.

2.  Select a feature class or query for which statistics will be
    calculated from the **Feature class to analyze** text box.

3.  From the **Analysis options** selection area, click the check box
    beside the statistics to be calculated.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The analysis
    options list is populated based on the geometry of the selected
    feature class or query.  All available analysis options are off when
    a feature class or query is first selected.  When the feature class
    or query is changed, all available analysis options are again turned
    off.  However, if the geometry type of the new feature class or
    query matches that of the old feature class or query, the
    user-selected options are retained.

4.  Verify the default output query name, or enter a new name in the
    **Query name** text box.

5.  Enter a description for the query. (Optional)

6.  Optional: Click **Units and Formats**, and change the values
    appropriately on the **Units and Formats ([Units and Formats Tab in
    GeoMedia Professional and GeoMedia
    Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
    .jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
    Essentials and GeoMedia
    Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
    .jumptemplate target="_self"})** tab of the **GeoWorkspace**
    **Coordinate System** dialog box.

7.  Verify the default option to display the statistics in a map window,
    or click the **Display results in map window** option to remove the
    checkmark and to **not** display the results in a map window.

8.  If you display the statistics in a map window, accept the active map
    window, select another existing map window, or enter a new map
    window name.

9.  Click **Style** to override the default display style for the
    statistics using the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box; then click **OK**.
    (Optional)

10. Verify the default option to display the statistics in a data
    window, or click the **Display results in data window** option to
    remove the checkmark and to **not** display the results in a data
    window.

11. If you display the statistics in a data window, accept the active
    data window, select another existing data window, or enter a new
    data window name.

12. Click **OK** to analyze the geometries.

###  {#section .heading3}

To Delete Small Areas or Short Lines

1.  Select **Analysis \> Analytical \> Analyze Geometry**.

    The **Analyze Geometry** dialog box opens.

2.  Select the feature class or query for which statistics will be
    calculated from the **Features to analyze** text box.

3.  Click the check boxes beside the **Area** and/or **Length**
    statistics.

4.  Verify the default output query name, or enter a new name in the
    **Query name** text box.

5.  Enter a description for the query. (Optional)

6.  Optional: Click **Units and Formats**, and change the values
    appropriately on the **Units and Formats ([Units and Formats Tab in
    GeoMedia Professional and GeoMedia
    Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833_2
    .jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
    Essentials and GeoMedia
    Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833_2
    .jumptemplate target="_self"})** tab of the **GeoWorkspace**
    **Coordinate System** dialog box.

7.  Click the **Display results in map window** option to remove the
    checkmark and to **not** display the results in a map window.
    (Optional)

8.  Verify that the **Display results in data window** option is
    checked.

9.  Accept the active data window, select another existing data window,
    or enter a new data window name.

10. Click **OK** to analyze the geometries.

11. In the data window, sort the area or length column. For example,
    select the columns for area or length, and use **Data \> Sort
    Ascending** to sort the data from lowest to highest.

12. Select the rows with an inappropriate area or length size.

13. Select **Edit \> Delete**.

    The data window is updated for the deletion.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Once your analysis results are displayed in a data window, you can fix
  the anomalies and see the results in the map window dynamically. To do
  so, set your map window properties to center items in the select set.
  When you select anomalies in the data window, the anomalies center and
  highlight in the map window. As you fix any problems, the results are
  shown automatically in the map window.
- As long as the analysis query or feature class is on the legend, any
  new feature created or existing feature that is edited will
  automatically have the statistics calculated and added to the
  **Analyze Geometry** query or feature class. Any edit that fixes a
  problem will also result in the feature class or query being
  automatically updated.
- Analyze Geometry query calculations are based on the GeoWorkspace
  coordinate system.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Features and                                                         |
| Categories](features_and_categories.htm){target="_self"}              |
|                                                                       |
| [Working with Feature                                                 |
| Classes](working_with_feature_classes.htm){target="_self"}            |
|                                                                       |
| [Working with Categories](131657.htm){target="_self"}                 |
|                                                                       |
| [Registering Data and Digitizing Features in GeoMedia Professional    |
| and GeoMedia Advantage](131658.htm){target="_self"}                   |
|                                                                       |
| [Displaying Geometry Information in GeoMedia                          |
| Professional](displaying_geometry_information.htm){target="_self"}    |
|                                                                       |
| [Working with Queued Edit](131787.htm){target="_self"}                |
|                                                                       |
| [Searching for Features](131789.htm){target="_self"}                  |
|                                                                       |
| [Using Styles](131800.htm){target="_self"}                            |
+-----------------------------------------------------------------------+
