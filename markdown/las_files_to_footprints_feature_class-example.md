##### LAS Files to Footprints Feature Class Example {#t367337 .heading5}

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} It is recommended that you use the
**Surface**, **Interpolation** and **Visualization** commands in the
**[Elevation
Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054
.jumptemplate target="_self"}** in lieu of the existing Grid Analysis
Surface, Interpolation and Visualization commands to create an output
layer from your elevation data, because the commands in the **Elevation
Workbench** have been designed to process grid layers much faster.
 These commands include **[Inverse Distance
Weighting](inverse_distance_weighting.htm "Inverse Distance Weighting"){#h368088
.jumptemplate target="_self"}**,
**[Spline](spline.htm "Spline"){#h368089 .jumptemplate
target="_self"}**, **[Smooth](smooth.htm "Smooth"){#h368090
.jumptemplate target="_self"}**, and **[Shaded
Relief](shaded_relief.htm "Shaded Relief"){#h368091 .jumptemplate
target="_self"}**.  Once you have created the desired output layers,
these layers can be further processed and analyzed using the existing
suite of Grid Analysis commands by using the Elevation Workbench **Save
to New Study Area** process.

### Data Requirements {#data-requirements .heading3}

In order to carry out the workflow described below, you need, at a
minimum, one LAS-formatted LiDAR file and a Coordinate System File (CSF)
that describes the projection parameters of the LAS-formatted LiDAR
files. In this particular sample workflow, the user wants to make use of
the **[Elevation
Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054_2
.jumptemplate target="_self"}** command with 457 LAS-formatted LiDAR
files.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **[LAS Files to Feature
Class](lasfilestofeatureclass-details.htm "LAS Files to Feature Class"){#h368077
.jumptemplate target="_self"}** command used in this example accepts
only LAS-formatted LiDAR files. The **[Create Elevation
Footprints](CreateElevationFootprints-Details.htm "Create Elevation Footprints"){#h447886
.jumptemplate target="_self"}** command accepts both LAS- and
LAZ-formatted LiDAR files.

### Convert a Collection of LAS-Formatted LiDAR Files to a Footprint Feature Class {#convert-a-collection-of-las-formatted-lidar-files-to-a-footprint-feature-class .heading3}

The **LAS Files to Feature Class** command is used for this step. It
should be noted that this command can convert thousands of LAS-formatted
LiDAR files; however, this example converts only 457 such files.

1.  On the **Grid** tab, in the **Utilities** panel, click **Grid \> LAS
    Files to Feature Class**.

    ![](o368079.png){#f368079 .hgdalloutputslinkedgeomediatemplate
    height="296" width="378" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Click **Add** to specify one or more LAS-formatted LiDAR files.

    ![](o368080.png){#f368080 .hgdalloutputslinkedgeomediatemplate
    height="296" width="380" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Click **Browse** to specify a coordinate system file.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The coordinate
    system file is required as it contains the projection information
    needed to correctly place the resulting features. If you have LAS
    files in multiple projections, your LAS files will have to be
    processed individually or as collections where the projection
    matches.

    ![](o368081.png){#f368081 .hgdalloutputslinkedgeomediatemplate
    height="42" width="352" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  Use the **Import type** drop-down list box to specify
    **Footprints**. In this example, **Footprints** is used as the
    **[Elevation
    Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054_3
    .jumptemplate target="_self"}** command takes footprints as input.

5.  Use the **Connection** drop-down list box to select a connection
    (i.e. a database location). If you do not have any read-write
    connections, use one of the Warehouse commands in GeoMedia Desktop
    to add/create a read-write connection to your workspace.

6.  Use the **Feature class** text box to specify a name for the output
    feature class (for example, Ottawa_County_LAS_Footprints).

    ![](o368082.png){#f368082 .hgdalloutputslinkedgeomediatemplate
    height="59" width="351" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  You could now execute the command, as it has all of the required
    information needed to process the LAS files. However, since this
    example is illustrating how to prepare elevation data for use with
    the **[Elevation
    Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054_4
    .jumptemplate target="_self"}** command, it advantageous to display
    the resulting footprints in the map window now.

8.  Ensure the **Display feature class in map window** option is
    checked.

    ![](o368083.png){#f368083 .hgdalloutputslinkedgeomediatemplate
    height="23" width="212" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  Click **OK** to start the conversion process.

10. Converting 457 files will take a couple of seconds. Once the
    conversion process has completed, a dialog box containing log
    information will be displayed. This dialog box will report any
    warnings or errors. If errors are encountered, the messages should
    be specific enough to allow you to diagnose the problem.

    ![](o368084.png){#f368084 .hgdalloutputslinkedgeomediatemplate
    height="221" width="360" vspace="0" hspace="0" align="bottom"
    border="0"}

11. Click **Close** to close the **LAS Files to Feature Class Log
    Summary** dialog box.

12. The feature class called Ottawa_County_LAS_Footprints will now
    contain a footprint record for each LAS-formatted LiDAR file. In
    this case, since the **Display feature class in map window** option
    was checked, a representation of the footprints should be displayed
    in the active map window.

    ![](o368085.png){#f368085 .hgdalloutputslinkedgeomediatemplate
    height="285" width="536" vspace="0" hspace="0" align="bottom"
    border="0"}

13. Double-click one of these footprints to display the **Properties**
    dialog box.

    ![](o368086.png){#f368086 .hgdalloutputslinkedgeomediatemplate
    height="147" width="320" vspace="0" hspace="0" align="bottom"
    border="0"}

14. You will notice that there is an attribute called **FileName** and
    that this attribute contains a pointer to the file on disk. This
    information is used by the **[Elevation
    Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054_5
    .jumptemplate target="_self"}** command to locate each file for
    processing.

15. These footprints can now be used in tandem with the **[Elevation
    Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054_6
    .jumptemplate target="_self"}** command. Specifically you can use
    these footprints to delineate an area of interest and in turn create
    a DEM from these footprints.

[Creating a DEM Using a Footprint Feature
Class](creating_a_dem_using_a_footprint_feature_class_example.htm "Creating a DEM Using a Footprint Feature Class Example"){#h368092
.jumptemplate target="_self"}
