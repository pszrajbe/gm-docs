##### LAS Files to Points Feature Class Example {#t367336 .heading5}

### Data Requirements {#data-requirements .heading3}

In order to carry out the workflow described below, you need, at a
minimum, one LAS-formatted LiDAR file and a Coordinate System File (CSF)
that describes the projection parameters of the LAS-formatted LiDAR
files.

### Convert two LAS Files to a Feature Class {#convert-two-las-files-to-a-feature-class .heading3}

The **LAS Files to Feature Class** command is used for this step. It
should be noted that this command can convert many LAS files; however,
this example converts only two such files.

1.  On the **Grid** tab, in the **Utilities** panel, click **Grid \>**
    **LAS Files to Feature Class**.

    ![](o368071.png){#f368071 .hgdalloutputslinkedgeomediatemplate
    height="296" width="375" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Click **Add** to specify one or more LAS files.

3.  Click **Browse** to specify a coordinate system file.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The coordinate
    system file is required as it contains the projection information
    needed to correctly place the resulting points. If you have LAS
    files in multiple projections, your LAS files will have to be
    imported individually or as collections where the projection
    matches.

4.  Select an **Import type** of **Points**.

5.  Use the **Connection** drop-down list box to select a connection
    (i.e. a database location). If you do not have any Read-Write
    connections, use the **Warehouse** command to add a Read-Write
    connection to your workspace.

    ![](o368072.png){#f368072 .hgdalloutputslinkedgeomediatemplate
    height="292" width="368" vspace="0" hspace="0" align="bottom"
    border="0"}

6.  Use the **Feature class** text box to specify a name for the output
    feature class.

    ![](o368073.png){#f368073 .hgdalloutputslinkedgeomediatemplate
    height="45" width="248" vspace="0" hspace="0" align="bottom"
    border="0"}

7.  You could now execute the command, as it has all of the required
    information needed to process the LAS files. However, there are some
    additional options you can choose. Specifically, you need to decide
    if you want the LiDAR points displayed in a map window or not, and
    if you want to create a **Filename** attribute during the conversion
    process.

8.  It is recommended that you *do not* display the LiDAR points in a
    map window unless absolutely necessary, as this can take a long time
    and will decrease the system's performance. In this example, we will
    not display the LiDAR points until they have been refined. Make sure
    the **Display feature class in map window** option is un-checked.

    ![](o368074.png){#f368074 .hgdalloutputslinkedgeomediatemplate
    height="24" width="215" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  The **Include file name as attribute** option can be very useful
    should you want to import a large collection of files and refine
    your data inside GeoMedia Desktop. For example, you could convert
    one hundred files into a **Feature Class**, and then use the
    resulting **FileName** attribute to thin the data to match what is
    needed for a specific project.

10. In this case, we are going to check the **Include file name as
    attribute** option to illustrate its effect on the results.

    ![](o368075.png){#f368075 .hgdalloutputslinkedgeomediatemplate
    height="24" width="172" vspace="0" hspace="0" align="bottom"
    border="0"}

11. Click **OK** to start the conversion process.

12. Once the conversion process has completed, a dialog box containing
    log information will be displayed. This dialog box will report any
    warnings or errors. If errors are encountered, the messages should
    be specific enough to allow you to diagnose the problem.

    ![](o368076.png){#f368076 .hgdalloutputslinkedgeomediatemplate
    height="219" width="356" vspace="0" hspace="0" align="bottom"
    border="0"}

13. The data from the two LAS files is now in a feature class called
    **N171_5665_5670_5675**.

[Creating a DEM Using a Point Feature Class
Example](creating_a_dem_using_a_point_feature_class_example.htm "Creating a DEM Using a Point Feature Class Example"){#h368078
.jumptemplate target="_self"}
