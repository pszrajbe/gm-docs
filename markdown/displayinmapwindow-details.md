#### Display Layer in Map Window {#t367120 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Display**.

This command allows the user to display grid layers as feature classes
in the GeoWorkspace map window. The **Display** command can be accessed
in two ways:

- On the **Grid** tab, in the **Layer** panel, click **Display** and
  then select the desired layer(s) from the resultant dialog box; or
- In the [Study Area
  list](list-detailssa.htm "Study Area List"){#h367618 .jumptemplate
  target="_self"} window, select the layer to be displayed, right-click
  to open the context menu, and choose **Display in Map Window**.

### Legend Formatting Rules and Results {#legend-formatting-rules-and-results .heading3}

The **Display** command contains logic that dictates how the image
feature class is inserted into a GeoMedia map window. The logic is as
follows:

1.  If the source Grid Analysis layer contains 256 or less
    ([grouped](groupingentries-details.htm "Grouping Legend Entries"){#h367623
    .jumptemplate target="_self"} and/or
    [ungrouped](groupingentries-details.htm "Grouping Legend Entries"){#h367623_2
    .jumptemplate target="_self"} zones), the resulting image feature
    class in the corresponding GeoMedia Legend window will contain
    sub-entries that will closely match the contents and formatting of
    the source Grid Analysis layer. For example:
    +--------------------------------------+--------------------------------------+
    | Source layer: A Grid Analysis layer  | Results: A GeoMedia image legend     |
    | with legend formatted to contain     | entry with sub-entries that reflects |
    | less than 256 zones, colored,        | the contents and format of the       |
    | elevation ranges formatted to        | source Grid Analysis layer.          |
    | reflect feet, and area in acres.     |                                      |
    |                                      | ![](o367620.png){#f367620            |
    | ![](o367619.png){#f367619            | .hgdalloutputslinkedgeomediatemplate |
    | .hgdalloutputslinkedgeomediatemplate | height="185" width="268" vspace="0"  |
    | height="304" width="237" vspace="0"  | hspace="0" align="bottom"            |
    | hspace="0" align="bottom"            | border="0"}                          |
    | border="0"}                          |                                      |
    +--------------------------------------+--------------------------------------+
2.  If the source Grid Analysis layer contains 257 or more
    ([grouped](groupingentries-details.htm "Grouping Legend Entries"){#h367623_3
    .jumptemplate target="_self"} and/or
    [ungrouped](groupingentries-details.htm "Grouping Legend Entries"){#h367623_4
    .jumptemplate target="_self"} zones), the resulting image feature
    class in the corresponding GeoMedia Legend window will not contain
    sub-entries. For example:
    +--------------------------------------+--------------------------------------+
    | Source layer: A Grid Analysis layer  | Results: A GeoMedia image legend     |
    | with legend containing greater than  | entry without sub-entries.           |
    | 256 zones.                           |                                      |
    |                                      | ![](o367622.png){#f367622            |
    | ![](o367621.png){#f367621            | .hgdalloutputslinkedgeomediatemplate |
    | .hgdalloutputslinkedgeomediatemplate | height="185" width="268" vspace="0"  |
    | height="240" width="187" vspace="0"  | hspace="0" align="bottom"            |
    | hspace="0" align="bottom"            | border="0"}                          |
    | border="0"}                          |                                      |
    +--------------------------------------+--------------------------------------+

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

If the grid layers share the same coordinate system as the workspace,
they will be positioned correctly in the map window with reference to
that coordinate system.

If the GeoWorkspace coordinate system is different from that of the
[Study Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}, the grid image is reprojected as needed to the
coordinate system of the GeoWorkspace. In this case, there may be a
positional error in placing the grid image in the map window.  The error
may be slight or severe, depending on the source and target coordinate
systems.

To view the grid layers in a different coordinate system, create a new
Study Area with the required coordinate system and use the
[Reproject](reprojectcopy-details.htm "Reproject/Copy to a Study Area"){#h367434
.jumptemplate target="_self"} command to copy the grid layers to the new
Study Area.

The [Cell Magnifier
Tool](cellmagnifiertool-details.htm "Cell Magnifier Tool"){#h367609
.jumptemplate target="_self"} can be used to view the cell values of a
grid layer displayed in the map window. The [Layer Drill-down
Tool](layerdrill-downtool-details.htm "Layer Drill-Down Tool"){#h367610
.jumptemplate target="_self"} can be used to display a table of
information for one or more layers displayed in the map window.

[Display in Map Window
Examples](displayinmapwindow-examples.htm "Display in Map Window Examples"){#h367626
.jumptemplate target="_self"}
