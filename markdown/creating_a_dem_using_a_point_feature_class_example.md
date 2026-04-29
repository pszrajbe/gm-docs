##### Creating a DEM Using a Point Feature Class Example {#t367338 .heading5}

The following workflow describes how to convert a collection of LiDAR
points that were stored in a warehouse connection into a DEM.

### Data Requirements {#data-requirements .heading3}

To carry out the workflow described, you need, at a minimum, one or more
LAS-formatted LiDAR files (LAS files) and a Coordinate System File (CSF)
that describes the projection parameters of the LAS files.

![](o368093.png){#f368093 .hgdalloutputslinkedgeomediatemplate
height="374" width="604" vspace="0" hspace="0" align="bottom"
border="0"}

There are many ways to perform this workflow. For example, you could
import a large selection of files, and then use the **Attribute Query**
command in GeoMedia Desktop to refine (thin) the data to contain only
those points that fall with in your area of interest (that is, use the
**Filename** attribute that gets created by the **LAS files to Feature
Class** command and create the query: **Filename = 'N1720685.las' OR
Filename = 'N1720680.las'**.

Or, as outlined in this particular example, simply import the files
needed to create a Grid Analysis DEM layer for the area of interest.

![](o368094.png){#f368094 .hgdalloutputslinkedgeomediatemplate
height="136" width="685" vspace="0" hspace="0" align="bottom"
border="0"}

Once a DEM layer has been created, you can leverage all of the robust
analytical tools in Grid Analysis.

The example workflow described here makes use of five steps:

1.  Use the **LAS Files to Feature Class** command to convert two **LAS
    Files** to a point **Feature Class**:

    ![](o368095.png){#f368095 .hgdalloutputslinkedgeomediatemplate
    height="78" width="410" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Use the **Attribute Query** command in GeoMedia Desktop to create a
    **GeoMedia Query** that contains the LiDAR points that match a
    specific classification type:

    ![](o368096.png){#f368096 .hgdalloutputslinkedgeomediatemplate
    height="137" width="333" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  If an existing Study Area does not already exist, use the **Define
    New** command to define a Study Area with a preferred cell
    resolution and an area of interest.

4.  Use the **Rasterize Features** command to create a **Grid Analysis
    Point Layer**:

    ![](o368097.png){#f368097 .hgdalloutputslinkedgeomediatemplate
    height="58" width="462" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  Use one of the Grid Analysis interpolation commands to convert
    **Grid Analysis Point Layer** to a **Grid Analysis DEM Layer**:

    ![](o368098.png){#f368098 .hgdalloutputslinkedgeomediatemplate
    height="177" width="593" vspace="0" hspace="0" align="bottom"
    border="0"}

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} There are numerous
    ways to convert LAS-formatted LiDAR files into a Grid Analysis DEM
    layer. The text below describes one such workflow.

### Create a GeoMedia Query {#create-a-geomedia-query .heading3}

LAS files contain a number of classifications. These classifications are
used to identify each return type. For example, return types can
represent Ground, Low Vegetation, Medium Vegetation, or Buildings
elevation values. Refer to the LAS Files to Feature Class help topic for
a detailed description of these classifications. You can choose to make
a DEM using any combination of these classifications. However, for the
purpose of this workflow, we will use only those points that have a
classification value of 2 (or represent Ground values).

1.  Use the **Attribute Query** command in GeoMedia Desktop to create
    the following query.

    ![](o368099.png){#f368099 .hgdalloutputslinkedgeomediatemplate
    height="235" width="339" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Save this query as **Ground Points**, and in this case, check the
    **Display query in data window** option. Normally, this is not
    needed, but for the purpose of this workflow, it will be used to
    illustrate the results of the **Include file name as attribute**
    option used in step 9 on the previous page.

3.  Once the query is complete, a data window will be displayed on your
    screen.

    ![](o368100.png){#f368100 .hgdalloutputslinkedgeomediatemplate
    height="217" width="541" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  You should now have a query containing only those points that
    represent ground points. However, notice the attribute called
    **FileName**. This attribute can be useful for thinning data to
    match a specific LAS file, and hence an area of interest.

5.  Click the **X** box to close the data window, as it is no longer
    needed.

### Rasterize Point Query to a Grid Analysis Point Layer {#rasterize-point-query-to-a-grid-analysis-point-layer .heading3}

Before any Grid processing can be done on the point data, the points
need to be converted to a format that Grid Analysis understands.

1.  On the **Grid** tab, in the **Layer** panel, click **Rasterize
    Features** to rasterize the GeoMedia query (**Ground Points**) to a
    Grid Analysis layer.

    ![](o368101.png){#f368101 .hgdalloutputslinkedgeomediatemplate
    height="237" width="243" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Select the **Query** called **Ground Points** from the **Rasterize
    features in** treeview.

    ![](o368102.png){#f368102 .hgdalloutputslinkedgeomediatemplate
    height="87" width="230" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Click **OK**.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_1
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} When a query is
    chosen as input into the **Rasterize Features** command, Grid
    Analysis will display an **Attribute Selection** dialog.

    ![](o368103.png){#f368103 .hgdalloutputslinkedgeomediatemplate
    height="216" width="316" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  There are a number of options. For further information on this
    dialog, see [Rasterize
    Features](rasterizefeatures-details.htm "Rasterize Features"){#h367600
    .jumptemplate target="_self"}.

5.  In this case, the example makes use of the **Elevation** attribute
    (this attribute contains the elevation value for each point) and a
    **Collision handling type** of **Replace**.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- The **Replace** option was selected in this case because the
  likelihood of multiple points landing spatially within a single cell
  is highly unlikely. However, if you think there is a possibility of
  multiple points falling in single cells, then the **Average** option
  is recommend.  
- Choosing a collision handling type other than **Replace** requires
  more processing, and therefore slows the conversion process.

1.  Select **Elevation** and **Replace** and then click **OK** to start
    the rasterization process.

2.  Once the rasterization process is complete, use the **Display**
    command to display the resulting layer in the GeoMedia map window.

    ![](o368104.png){#f368104 .hgdalloutputslinkedgeomediatemplate
    height="388" width="625" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Use the **Zoom** tools in GeoMedia Desktop to zoom in this data.

    ![](o368105.png){#f368105 .hgdalloutputslinkedgeomediatemplate
    height="388" width="625" vspace="0" hspace="0" align="bottom"
    border="0"}

You may notice that there are VOID areas between some of the NON-VOID
cells. The NON-VOID cells contain the values that were stored in the
**Elevation** attribute. However, before any surface analysis can be
done on this data, it should first be converted into a DEM.

### Create a DEM from the Grid Analysis Point Layer {#create-a-dem-from-the-grid-analysis-point-layer .heading3}

Grid Analysis contains a number of interpolation commands. Interpolation
commands are used to estimate unknown values. In this case, we are going
to use a specific command; however, you should choose the Interpolation
command that best fits your specific interpolation needs.

1.  On the **Grid** tab, in the **Analysis** panel, click
    **Interpolation \> IDW** to convert the Grid Analysis Point layer
    into a DEM.

    ![](o368106.png){#f368106 .hgdalloutputslinkedgeomediatemplate
    height="350" width="290" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Once this command completes, you will have a DEM.

    ![](o368107.png){#f368107 .hgdalloutputslinkedgeomediatemplate
    height="341" width="550" vspace="0" hspace="0" align="bottom"
    border="0"}

3.  Use the **Information** command to set the **Data units** to match
    your data. In the sample below, the **Data units** have been set to
    **Meters**.

    ![](o368108.png){#f368108 .hgdalloutputslinkedgeomediatemplate
    height="359" width="383" vspace="0" hspace="0" align="bottom"
    border="0"}

4.  If you want to learn how to convert a DEM from meters to feet, see
    the How-Do-I document entitled **Convert Meters to Feet**.

5.  With the above step complete, you now have a DEM that can be further
    refined using commands such as **Smooth**, **Fill Depressions**, or
    **Fill Pits**, or this command can be used as input into any Grid
    Analysis command without refinements.
