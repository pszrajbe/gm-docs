#### Using a GeoMedia Text Connection to Import XYZ (Text) Data into Grid Analysis {#t367422 .heading4}

GeoMedia Text Connections allow the user to connect GeoMedia Desktop to
a text source such as a delimited X, Y, Z file.  Text files are commonly
used to distribute elevation data; however, if you are going to be
making extensive use of the text data and the data is large (that is, in
excess of 1.5 million points), you may want to consider converting the
data to a feature class.  Feature classes handle larger pieces of data
much more efficiently/effectively then text connections.

Below is a procedure for connecting a text file to a GeoMedia
GeoWorkspace:

1.  Use the GeoMedia Desktop utility **Define Text File Server Format
    File** to create a TFD file.

2.  Use the **New Connection** command in GeoMedia Desktop to create a
    Text File warehouse connection to the data in question.

3.  Use the **Add Legend Entries** command in GeoMedia Desktop to
    display the contents of the text file in a map window.

4.  Use the **Define New** command in Grid Analysis to create a Study
    Area that contains the points that you want to process as a Grid
    layer.

    ![light_bulb_icon](light_bulb_icon.png){#f769381
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} Create a Study Area
    that makes sense for the point data (i.e., select a cell resolution
    that ideally leaves small one-cell to five-cell VOID gaps between
    each non-VOID cell).  The larger the gaps, the greater the amount of
    interpolation, and the greater the amount of interpolation, the
    lower the confidence level.

5.  It is recommended that you use the **Attribute Query** command in
    GeoMedia Desktop to put the point data into a query, and then make
    use of the [point collision detection
    options](pointcollisiondetection.htm "Point Collision Detection"){#h367693
    .jumptemplate target="_self"} within the [Raster Legend
    Entries](rasterizelegendentry-details.htm "Rasterize Legend Entries"){#h367432
    .jumptemplate target="_self"} command or the [Rasterize
    Features](rasterizefeatures-details.htm "Rasterize Features"){#h367600
    .jumptemplate target="_self"} command to control the point collision
    process, and hence import the data into the pre-defined Study Area.

6.  Once the point data has been converted to a Grid layer, examine the
    results.  If VOID data exists and a continuous surface is required,
    use one of the interpolation commands to estimate the values of the
    VOID cells.

See the Appendix in the **Points to DEM Blended** tutorial at [Grid
Analysis
Tutorials](http://community.hexagongeospatial.com/t5/Tutorials/Grid-Analysis/ta-p/604){.jumptemplate
target="_self"} for more information on interpolation methods.
