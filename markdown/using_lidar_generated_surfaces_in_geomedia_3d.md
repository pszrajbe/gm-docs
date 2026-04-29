#### Using LiDAR Generated Surfaces in GeoMedia 3D Example {#t367353 .heading4}

Using a similar workflow to that noted above, a collection of
LAS-formatted LiDAR files were used to create a bare earth DEM for an
area within Yosemite National Park (California USA). A synopsis of this
workflow is provided below

1.  The **[LAS Files to Feature
    Class](lasfilestofeatureclass-details.htm "LAS Files to Feature Class"){#h368077
    .jumptemplate target="_self"}** command was used to create the LiDAR
    footprints for the area of interest.

    ![](o368159.png){#f368159 .hgdalloutputslinkedgeomediatemplate
    height="182" width="331" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  The **[Elevation
    Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h448747
    .jumptemplate target="_self"}** command was used to create a Bare
    Earth DEM. This area contained over 216 million LiDAR points.

    ![](o368160.png){#f368160 .hgdalloutputslinkedgeomediatemplate
    height="162" width="244" vspace="0" hspace="0" align="bottom"
    border="0"}

    Processing chain used to create bare earth DEM for Yosemite National
    Park.

3.  Once the Bare Earth DEM file was generated, it was saved to a Study
    Area using the **File \> Save to New Study Area** command.

4.  The Grid Analysis layer (DEM) was then colored using the **[View
    Legend](viewlegends-details.htm "View Legend..."){#h367437
    .jumptemplate target="_self"}** command.

    ![](o368161.png){#f368161 .hgdalloutputslinkedgeomediatemplate
    height="179" width="323" vspace="0" hspace="0" align="bottom"
    border="0"}

5.  This DEM was exported to a 32-bit data TIFF using the **[Export to
    File](exporttofile-details.htm "Export to File"){#h367615
    .jumptemplate target="_self"}** command.

6.  This was done so that the DEM data could be used as a surface layer
    inside of GeoMedia 3D.

7.  The 32-bit data was added to a GeoMedia 3D map window as a new
    surface layer using the **Add Surfaces** command in GeoMedia 3D.

8.  The color representation was then added as an overlay in GeoMedia 3D
    and a translucency of 50 % was applied.

    ![](o368162.png){#f368162 .hgdalloutputslinkedgeomediatemplate
    height="288" width="515" vspace="0" hspace="0" align="bottom"
    border="0"}

    [Top down view of DEM in GeoMedia 3D.]{.small}

9.  Once in GeoMedia 3D, the GeoMedia 3D navigation tools were used to
    explore the results.

    ![](o368163.png){#f368163 .hgdalloutputslinkedgeomediatemplate
    height="289" width="514" vspace="0" hspace="0" align="bottom"
    border="0"}

    [Low oblique view of DEM in GeoMedia 3D]{.small}

    ![](o368164.png){#f368164 .hgdalloutputslinkedgeomediatemplate
    height="286" width="511" vspace="0" hspace="0" align="bottom"
    border="0"}

    [High oblique view of DEM in GeoMedia 3D]{.small}
