#### Creating a DEM Using the Elevation Workbench Example {#t367352 .heading4}

### Data Requirements {#data-requirements .heading3}

In order to carry out the workflow described below, you need a feature
class of elevation footprints (in this case, a collection of LiDAR
footprints is used). This type of feature can be created using the
**[LAS Files to Feature
Class](lasfilestofeatureclass-details.htm "LAS Files to Feature Class"){#h368077
.jumptemplate target="_self"}** command for LAS format files, or the
**[Create Elevation
Footprints](CreateElevationFootprints-Details.htm "Create Elevation Footprints"){#h447886
.jumptemplate target="_self"}** command for LAS and LAZ format files.

![](o467726.png){#f467726 .hgdalloutputslinkedgeomediatemplate
height="266" width="517" vspace="0" hspace="0" align="bottom"
border="0"}

A footprint feature containing 457 records representing a single county
of data.

In the example provided above, the **[LAS Files to Feature
Class](lasfilestofeatureclass-details.htm "LAS Files to Feature Class"){#h368077_2
.jumptemplate target="_self"}** command was used to process a collection
of LAS-formatted LiDAR files into a feature class containing footprints.
Alternatively, you can use a collection of LAS-formatted LiDAR
footprints created by TerraShare. In either case, the important
component of the footprint feature is the attribution. Namely, the
**[Elevation](lidarworkbench-details.htm "Elevation Workbench"){#h448747
.jumptemplate target="_self"}**
[](lidarworkbench-details.htm "Elevation Workbench"){#h448747_2
.jumptemplate target="_self"}
**[Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h448747_3
.jumptemplate target="_self"}** command can make use of any area
feature, as long as the area feature has a text-based attribute
containing the storage location of each LAS file for each footprint. In
the example below, each footprint record contains an attribute called
**FileName,** and this attribute contains a fully qualified LAS file
name.

![](o467963.png){#f467963 .hgdalloutputslinkedgeomediatemplate
height="207" width="416" vspace="0" hspace="0" align="bottom"
border="0"}

A GeoMedia data window showing a text-based attribute with the file
location for each footprint in the collection.

If you attempt to use an area feature class with the **Elevation**
**Workbench** command that contains multiple text attributes, you will
be prompted to specify which one of the text attributes contains the
file location.

![](o368125.png){#f368125 .hgdalloutputslinkedgeomediatemplate
height="83" width="237" vspace="0" hspace="0" align="bottom" border="0"}

**File Name Attribute Selection** dialog box - Appears only when the
selected feature contains two or more text attributes.

### Defining Input Files and Filters for the Elevation Workbench Command {#defining-input-files-and-filters-for-the-elevation-workbench-command .heading3}

The **Elevation** **Workbench** command is a modeless dialog box and
therefore it works independent of the feature selection process. Namely,
you can use the selection tool within GeoMedia Desktop to select the
footprints in tandem with utilizing the **Elevation Workbench** command.

The process of defining input for the **Elevation Workbench** command
is: select the footprint or footprints you want to process, activate the
**Elevation Workbench** command, and then choose either the **Tools \>
Source Data \> Load from Selected Footprints** command or the **Tools \>
Source Data \> Refresh from Selected Footprints** command. In this
section, you will learn how to use both the load and refresh options.

1.  On the **Grid** tab, in the **Analysis** panel, click **Elevation
    Workbench**.

    ![](o467964.png){#f467964 .hgdalloutputslinkedgeomediatemplate
    height="189" width="306" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Move the **Elevation** **Workbench** dialog box to the upper-left
    region of your GeoMedia map window.

3.  If you do not have any footprints displayed, use the **Add Legend
    Entries** command in GeoMedia Desktop to display your footprints.
    Once you have done so, you should see both your GeoMedia map window
    and the **Elevation Workbench** dialog box in context of one
    another.

4.  Since the **Elevation Workbench** takes selected footprints as
    input, enable the GeoMedia **Selection** tool.

5.  Select a collection of footprints.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you cannot
    select the footprints, ensure that the legend entry containing your
    footprints is locatable (that is, the **Locatable** option is
    toggled on).

    - In this workflow, 64 contiguous footprints features (highlighted
      in yellow) are selected.

      ![](o467965.png){#f467965 .hgdalloutputslinkedgeomediatemplate
      height="262" width="509" vspace="0" hspace="0" align="bottom"
      border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} The Footprint
    selections do not need to be adjacent to one another nor do they
    need to be contiguous; however, interpolating large open areas is
    not recommended, as interpolations of this size (not containing any
    source data) are not likely to yield quality results.

    - If you want to process areas that are not adjacent or contiguous,
      it is recommended that you process each patch using separate
      processing chains.

    - For example, given the footprint pattern above, you may want to
      consider two processing chains (one chain for each contiguous
      clump of footprints).

      ![](o368130.png){#f368130 .hgdalloutputslinkedgeomediatemplate
      height="244" width="440" vspace="0" hspace="0" align="bottom"
      border="0"}

    - It is important to understand that the extents of the footprints
      are used to determine the extents of the temporary Grid Analysis
      layer that gets generated.

    - If you were to process the footprints noted above in two passes,
      the number of non-VOID cells would be reduced dramatically given
      the relative coverage of the elevation data.

      ![](o368131.png){#f368131 .hgdalloutputslinkedgeomediatemplate
      height="251" width="443" vspace="0" hspace="0" align="bottom"
      border="0"}

    - You can process this data using one process chain; however when
      you do this the entire area is treated as one Grid Analysis layer
      and therefore a large proportion of cells will be VOID.

      ![](o368132.png){#f368132 .hgdalloutputslinkedgeomediatemplate
      height="256" width="445" vspace="0" hspace="0" align="bottom"
      border="0"}

    - You need to be careful when using choosing interpolation methods
      when a large number of VOID cells are present. For example, the
      options with this **Spline** interpolation method should be chosen
      to reduce the search areas as, if the search area is too large,
      the interpolation process will take a long time to complete and,
      given the lack of known values, the estimated values cannot be
      trusted.

    - Given the sample footprints below, four individual process passes
      are therefore recommended.

      ![lidar wb 11 New](o368133.png){#f886222
      .hgdalloutputslinkedgeomediatemplate height="215" width="296"
      vspace="0" hspace="0" align="bottom" border="0"}

6.  Click anywhere within the **Elevation Workbench** dialog box to
    enable it.

7.  Select **Tools \> Source Data \> Load from Selected Footprints.** In
    this particular example, LAS data is being used, and therefore the
    **LiDAR Source Data Properties** dialog box is displayed.

    ![](o467966.png){#f467966 .hgdalloutputslinkedgeomediatemplate
    height="311" width="333" vspace="0" hspace="0" align="bottom"
    border="0"}

    - This dialog box allows you to control the data requests for the
      selected LAS footprints. For example, you could use the filtering
      options to request points that have a classification equal to
      Ground.
    - The intent of this section is not to describe every option within
      this **LiDAR Source Data Properties** dialog box; for detailed
      information regarding each option, see **[Elevation
      Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054
      .jumptemplate target="_self"}**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you attempt to
    load elevation data based upon a collection of footprints that do
    not point to LAS- or LAZ-formatted LiDAR files, no dialog box will
    be displayed; however, a number of system checks will be performed.
    If the files pass these checks, the data will load automatically.
    For more information on these system checks, see **[Loading
    Non-LiDAR Elevation Data
    Sources](447364.htm "Loading Non-LiDAR Elevation Data Sources"){#h468141
    .jumptemplate target="_self"}**.

8.  Use the **Cell resolution** text box and **Unit** drop-down list to
    specify a preferred cell resolution. In this example, **7 svy_ft**
    is specified, as the elevation data used in this example was
    acquired at this resolution.

    - It is suggested that you use the resolution of the input elevation
      data to specify the cell resolution parameter. For example, if
      your elevation data were collected at a resolution of 2.25 meters,
      use this value or slightly larger/smaller value as your cell
      resolution value. Using a value that is similar to your sources
      should balance the number of non-VOID cells with the [number of
      coincident
      points](pointcollisiondetection.htm "Point Collision Detection"){#h367693
      .jumptemplate target="_self"}.

      ![](o368135.png){#f368135 .hgdalloutputslinkedgeomediatemplate
      height="320" width="320" vspace="0" hspace="0" align="bottom"
      border="0"}

    [An 11-by-11 matrix illustrating a reasonable balance of non-VOID
    cells to VOID cells.]{.small}

    - Ideally when creating a continuous data set from a matrix of
      points, you do not want too many VOID cells nor do you want too
      many coincident points. Coincident points occur when multiple
      points fall spatially within the same cell.
    - If you have too many VOID cells, you will have to rely on
      interpolation techniques to estimate a value for the VOID cells
      and if you have too many coincident points, the system will have
      to estimate a value for these cells using the [Collision handling
      method](pointcollisiondetection.htm "Point Collision Detection"){#h367693_2
      .jumptemplate target="_self"} you specify.
    - In short, you want to minimize the number of estimated cells in
      your end product.

9.  Click **Unselect All** to uncheck all **Classification** types.
    - In this example, we want to demonstrate how to create a bare earth
      DEM.
    - If you wanted to create a DEM with other classifications, ensure
      that the classification or classifications you want are checked to
      ensure that they are included as part of the final results.
    - Items that contain a check mark are included in the filter. For
      example, if you place check marks beside 2 - Ground, 3 - Low
      vegetation, 4 - Medium vegetation, and 5 - High vegetation, all
      points containing these classifications will be returned for
      processing.

10. Check the **2 - Ground** option.

    ![](o467967.png){#f467967 .hgdalloutputslinkedgeomediatemplate
    height="115" width="315" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Not all LAS- and
    LAZ-formatted elevation data sets follow the standards for
    classification and given this, your data set may be classified
    differently than the default classification Grid Analysis provides.
    If this is the case, you can use **Customize** to modify the
    classification table to reflect your data set.

11. For now, the remainder of the options can be left as default.

    ![](o467969.png){#f467969 .hgdalloutputslinkedgeomediatemplate
    height="311" width="333" vspace="0" hspace="0" align="bottom"
    border="0"}

12. Click **OK** to accept the filters.

13. Once you have clicked **OK**, the **LiDAR Source Data Properties**
    dialog box will close and the **Elevation Workbench** dialog box
    will update to reflect this step in the process chain.

    ![](o467971.png){#f467971 .hgdalloutputslinkedgeomediatemplate
    height="188" width="303" vspace="0" hspace="0" align="bottom"
    border="0"}

    - Unlike other steps within a process chain, the Source selection
      step will always be the first step in the chain and therefore it
      cannot be moved from this position.
    - In this example, 28,530,805 points will be considered for
      processing.
    - If you wanted to change the filters, all you need to do is double
      click on the **Source Elevation Data (64 sources containing
      28,530,805 points)** entry. This would in turn display the **LiDAR
      Source Data Properties** dialog box again so that changes can be
      made.

14. Click **Refresh** to process the specified data sources and filters.

    - This process may take a few seconds or a few minutes to complete.
      The processing time depends on the number of source points, the
      cell resolution, and the number of processors you have on your
      system.
    - As the number of source points increases, the time to process
      increases.
    - As the cell resolution value decreases, the time to process
      increases.
    - As the number of processors increases, the time to process
      decreases. However, given that there is a threshold at which files
      can be read from a disk, you may not experience speed improvements
      beyond 4 to 8 processors. Specifically, processing time may
      flatten as more processors are used.
    - Given these factors, a progress indicator has been provided to
      help you estimate the overall processing time. This progress
      indicator is located in the lower-left corner of the GeoMedia
      application Window. This indicator displays the text \"Processing
      LiDAR tile XX of XX\" and can be used to help estimate time to
      completion.
    - Once the process completes, the results will be displayed in the
      active map window as a temporary Grid Analysis layer.

    ![](o467972.png){#f467972 .hgdalloutputslinkedgeomediatemplate
    height="264" width="516" vspace="0" hspace="0" align="bottom"
    border="0"}

15. On the **Grid** tab, in the **Layer** panel, click **Cell
    Magnifier** to enable it.

16. Move your cursor over the temporary Grid Analysis layer and click.
    This will display the **Cell Magnifier**.

    ![](o467973.png){#f467973 .hgdalloutputslinkedgeomediatemplate
    height="266" width="516" vspace="0" hspace="0" align="bottom"
    border="0"}

17. Notice that all of the data values in the **Cell Magnifier** are
    rounded to the nearest whole number.

18. Click anywhere within the **Elevation Workbench** dialog box to
    enable it again.

19. Enter **0.1** into the **Precision** text box.

    ![](o467974.png){#f467974 .hgdalloutputslinkedgeomediatemplate
    height="27" width="457" vspace="0" hspace="0" align="bottom"
    border="0"}

    - This modification will instruct Grid Analysis to return all data
      values with one level of precision.
    - For more information about setting the precision value, see
      [Output
      Precision](outputprecision.htm "Output Precision"){#h367534
      .jumptemplate target="_self"}.

20. Click **Refresh** again to re-import the specified data and display
    it in the active map window as a temporary Grid Analysis layer.

21. Move your cursor over the temporary Grid Analysis layer again and
    click. This will update the values in the **Cell Magnifier**.

22. Notice that the cell values are now rounded to the nearest tenth.

    ![](o467975.png){#f467975 .hgdalloutputslinkedgeomediatemplate
    height="262" width="509" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_4
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can modify the
    input parameters/filters for your source data at anytime.

    - However, should you want to update the select set and process
      another collection of footprints, you need to reselect the
      footprints then choose **Tools \> Source Data \> Update from
      Selected Footprints**. You will need to select a new set of
      footprints and then the **Tools \> Source Data \> Update from
      Selected Footprints** command to specify the new footprints.

    - Notice that in the example below, a new collection of footprints
      is populated to reflect the new select set.

      ![](o467976.png){#f467976 .hgdalloutputslinkedgeomediatemplate
      height="262" width="508" vspace="0" hspace="0" align="bottom"
      border="0"}

### Interpolating Unknown Values {#interpolating-unknown-values .heading3}

Interpolation is not a simple process; understanding some principles can
help when making decisions about what interpolation process to use and
which parameters to use. For additional information about Interpolation,
see
[Interpolation](interpolation_explained.htm "Interpolation"){#h368117
.jumptemplate target="_self"}.

Using a cell resolution of 7 survey feet created an incomplete surface.
Specially, the surface contains VOID areas. If you were to examine the
Grid Analysis layer in the example above, you would notice that the VOID
areas are small (typically no larger than one or two cells wide). This
is a good representation of the data as interpolating VOID patches of
one or two cells is appropriate given the resolution of this data. In
this section, you will use the **Inverse Distance Weighting** and
**Spline** commands to interpolate new values for each VOID cell.

1.  Choose **Tools \> Interpolation \> Inverse Distance Weighting** to
    display the **Inverse Distance Weighting Interpolation** dialog box.

    ![](o467978.png){#f467978 .hgdalloutputslinkedgeomediatemplate
    height="170" width="274" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381_5
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} For information
    regarding each Inverse Distance Weighting option, see
    [IDW](idw-details.htm "IDW"){#h367452 .jumptemplate target="_self"}.

2.  In this particular case, all of the default parameters are
    appropriate for this data. Given this, just click **OK** to accept
    the settings and close the **Inverse Distance Weighting
    Interpolation** dialog box.

3.  Once you have clicked **OK**, the **Inverse Distance Weighting
    Interpolation** dialog box will close and the **Elevation**
    **Workbench** dialog box will update to reflect this new step in the
    chain.

    ![](o467979.png){#f467979 .hgdalloutputslinkedgeomediatemplate
    height="191" width="306" vspace="0" hspace="0" align="bottom"
    border="0"}

    - Notice that there is now a second step in the processing chain
      (**Inverse Distance Weighting Result Layer**).

4.  Click **Refresh** to update the active map window with the final
    step in the process chain (that is, data that includes the
    interpolation step).

    ![](o467980.png){#f467980 .hgdalloutputslinkedgeomediatemplate
    height="261" width="509" vspace="0" hspace="0" align="bottom"
    border="0"}

    - You do not have to process from the first step through to the last
      step. You can process to a specific step in a process chain simply
      by selecting a step in the processing chain and then clicking the
      Refresh button. If a step is selected in the processing chain, the
      workbench only refreshes the contents of the active map window to
      the selected step and all other steps are ignored.
    - If no steps are selected, the entire chain is processed.

5.  Zoom in on the temporary Grid Analysis layer so that you can better
    examine the results of this two-step process.

    ![](o467981.png){#f467981 .hgdalloutputslinkedgeomediatemplate
    height="262" width="509" vspace="0" hspace="0" align="bottom"
    border="0"}

    - The area used in this example is relatively flat (400 feet to 600
      feet), but from the example provided above, you should see two
      depressions (representing two quarries) and a couple of river
      valleys.
    - You may also notice that a few VOID cells still remain. These VOID
      cells were not interpolated during the Inverse Weighted Average
      interpolation step as the search radius we provided was too small.
      However, instead of enlarging the search radius, we are going to
      append a Spline interpolation step onto the processing chain.

6.  Choose **Tools \> Interpolation \> Spline** to display the
    **Spline** dialog box.

    ![](o467982.png){#f467982 .hgdalloutputslinkedgeomediatemplate
    height="162" width="282" vspace="0" hspace="0" align="bottom"
    border="0"}

    - For information regarding each Spline option, see
      [Spline](spline-details.htm "Spline"){#h367454 .jumptemplate
      target="_self"}.

7.  In this case, all of the default parameters are appropriate for this
    data. Given this, just click **OK** to accept the settings and close
    the **Spline** dialog box.

8.  Once you have clicked **OK**, the **Spline** dialog box will close
    and the **Elevation** **Workbench** dialog box will update to
    reflect this new step in the chain.

    ![](o467984.png){#f467984 .hgdalloutputslinkedgeomediatemplate
    height="187" width="308" vspace="0" hspace="0" align="bottom"
    border="0"}

9.  Notice the third step in the chain.  Click **Refresh** to update the
    active map window with the new data (that is, data that includes
    this second interpolation step).

    ![](o467986.png){#f467986 .hgdalloutputslinkedgeomediatemplate
    height="262" width="509" vspace="0" hspace="0" align="bottom"
    border="0"}

    - All of the VOID cells have been replaced with an estimated value.
    - We now have a complete bare earth DEM and this can be persisted to
      a Grid Study Area for further processing.

### Saving Elevation Workbench Layers to a Study Area {#saving-elevation-workbench-layers-to-a-study-area .heading3}

Grid Analysis contains a wide variety of Grid processing commands and
the layers that you create using the **Elevation Workbench** command can
be saved to a Study Area so that additional processes can be applied to
data. In this section, you will learn how to output all layers created
by the **Elevation Workbench** to a new Study Area.

1.  Choose **File \> Save to New Study Area** to display the **Save to
    New Study Area** dialog box.

2.  Use the **Connection** drop-down list to specify the target
    connection. (In this case, the value **SampleDB** was specified).

3.  Input a Study Area name into the **Name** text box. In this case,
    the default name Elevation Workbench was overwritten with **Ottawa
    County DEM**.

4.  Select the layer or layers you wish to persist to the new Study
    Area. In this example, all three layers were selected.

    ![](o368151.png){#f368151 .hgdalloutputslinkedgeomediatemplate
    height="196" width="243" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **Save** to save the selected layer to the specified Study
    Area.

6.  Once the save is complete, go to the **Grid** tab, in the **Study
    Area** panel, and click **List** to display the **Study Area List**
    dialog box.

7.  You should notice the new Study Area and the new layers. You can now
    use the contents of this Study Area to perform further processing.

    ![](o447362.png){#f447362 .hgdalloutputslinkedgeomediatemplate
    height="168" width="187" vspace="0" hspace="0" align="bottom"
    border="0"}

### Saving a Workflow {#saving-a-workflow .heading3}

Once you have perfected a process, you can save this workflow to disk
for use in the future. In this section, you will learn how to save a
workflow to disk.

1.  Choose **File \> Save As** to display the **Save As** dialog box.

    ![](o447369.png){#f447369 .hgdalloutputslinkedgeomediatemplate
    height="275" width="452" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Use the controls in this dialog box to save the workflow to a
    preferred name and preferred location on disk.

3.  In this example, the file was saved as **Create Bare Earth
    DEM.xml**, as this workflow creates a bare earth DEM.

4.  Once a workflow has been saved, it can be reopened using the **File
    \> Open** command.

5.  In the example, below we will modify this process chain to create an
    intensity image.

### Creating an Intensity using a Footprint Feature Class {#creating-an-intensity-using-a-footprint-feature-class .heading3}

Some elevation data sets include intensity information, if this
information is present, you can use it to create an intensity image from
your source data. Building on the example provided above, in this
section you will learn how to create an intensity image from an
elevation data source.

1.  Double click on the first entry in the chain to display the **LiDAR
    Source Data Properties** dialog box again. In this example, this
    entry is called **Source Elevation Data (64 sources containing
    28,223,146 points)** entry. This would in turn display the **LiDAR
    Source Data Properties** dialog box.

    ![](o467987.png){#f467987 .hgdalloutputslinkedgeomediatemplate
    height="311" width="333" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Use the **Data value return** drop-down list to specify
    **Intensity**.

    ![](o467988.png){#f467988 .hgdalloutputslinkedgeomediatemplate
    height="71" width="172" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Click **OK** to accept this change.

4.  Click on the last step in the process chain.

    ![](o467990.png){#f467990 .hgdalloutputslinkedgeomediatemplate
    height="190" width="305" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Click **Refresh** to update the temporary Grid Analysis layer in the
    active map window.

    ![](o467992.png){#f467992 .hgdalloutputslinkedgeomediatemplate
    height="262" width="509" vspace="0" hspace="0" align="bottom"
    border="0"}

    - You now have an intensity image that corresponds with the bare
      earth DEM create above. You can save this processing chain and you
      can save this layer to a Grid Analysis layer and use it in tandem
      with the bare earth DEM created earlier in this workflow.

    - In the example below, the two layers were blended together to
      create an intensity image that is color-coded by LiDAR bare earth
      elevation.

      ![](o368158.png){#f368158 .hgdalloutputslinkedgeomediatemplate
      height="495" width="242" vspace="0" hspace="0" align="bottom"
      border="0"}
