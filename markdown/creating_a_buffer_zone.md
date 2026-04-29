### Creating a Buffer Zone {#t131907 .heading3}

Use **Buffer Zone** to create a [buffer
zone](javascript:toggleInline('131736') "buffer zone"){#h131736
.expandinginlinetemplate target="_self"}[ A designated area around or
within a feature or features on which you can perform spatial
analysis.]{#d131736 .expandinginline style="display:none"} for a
[feature
class](javascript:toggleInline('130930') "feature class"){#h130930
.expandinginlinetemplate target="_self"}[ The classification to which
each instance of a feature is assigned. For example, a data set
generally consists of several feature classes, such as roads, bridges,
schools, and churches.]{#d130930 .expandinginline style="display:none"}
in any open
[warehouse](javascript:toggleInline('130799') "warehouse"){#h130799
.expandinginlinetemplate target="_self"}[ Source of geographic data for
the software.]{#d130799 .expandinginline style="display:none"} or for
queries in the current
[GeoWorkspace](javascript:toggleInline('130795') "GeoWorkspace"){#h130795
.expandinginlinetemplate target="_self"}[   A file through which you
view geographic data. If you are connected to a read-write warehouse,
you can also place and manipulate data from the GeoWorkspace.]{#d130795
.expandinginline style="display:none"} . You can define and place buffer
zones around point, linear, area, and compound feature classes (not
graphics text, image, or nongraphic features) or around the results of a
query.  Many variations of input distance values are supported,
including stacks, rings, and buffer zones in the interior of areas.  The
buffer zone distance can be of two kinds, constant or variable, and you
can specify the buffer zone end cap type for linear features and whether
or not the output buffer zones are to be merged.

1.  Select **Analysis \> Analytical \> Buffer Zone**.

2.  From the **Buffer zone around** drop-down list on the **[Buffer
    Zone](buffer_zone_dialog_box.htm "Buffer Zone Dialog Box"){#h131734
    .jumptemplate target="_self"}** dialog box, select the feature class
    or [query](javascript:toggleInline('130884') "query"){#h130884
    .expandinginlinetemplate target="_self"}[ To request information
    from a database; also the request itself. You run queries on feature
    classes and on other queries. You can define both attribute filter
    and spatial queries. Labels and joins can also be stored as
    queries.]{#d130884 .expandinginline style="display:none"} to be used
    to create the buffer zones.

3.  Select the **Constant** distance box, and type the distance value
    and unit to be used for the buffer zone.  If you type a multiple
    distance, separate each distance with a semicolon using the format:
    begindistancevalue1:enddistancevalue1;begindistancevalue2:enddistancevalue2;
    begindistancevalue3:enddistancevalue3; and so on. For example using
    3:6;15:20 produces a buffer at 3, 6, 15 and 20 units of measure from
    the feature selected. The colon and semi-colon are fixed delimiters.

    -OR-

    Select the **Variable** option and choose an attribute and unit from
    the drop-down list.

4.  Select the appropriate **Linear endcap type**.

5.  Select the **Merge touching buffer zones** option if you want the
    buffer zone to be merged around all features where the buffer zones
    overlap.  If you want to create a buffer zone for each feature, do
    not select this option.

6.  Type a name in the **Query name** field to override the default,
    and, optionally, type a description in the **Description** field.

7.  Check the **Display buffer zones in map window** check box, and
    choose in the **Map window name** field the map window in which to
    display the buffer zones.

    OR

    To **not** display the buffer zones in the map window, uncheck the
    **Display buffer zones in map window** check box.

8.  If you want to specify a new style for the new buffer zone, click
    the **Style** button to open the **[Select
    Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
    .jumptemplate target="_self"}** dialog box, and edit the styles as
    appropriate. See [Creating, Editing, and Managing
    Styles](creating_editing_and_managing_styles.htm "Creating, Editing, and Managing Styles"){#h131908
    .jumptemplate target="_self"} for more information.

9.  Check the **Display buffer zones in data window** check box, and
    choose in the **Data window name** field the data window in which to
    display the buffer zones.

    OR

    To **not** display the buffer zones in a data window, uncheck the
    **Display buffer zones in data window** check box.

10. Click **OK**.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- Buffer zones are always produced in azimuthal equidistant space and
  are transformed to the coordinate system of the feature class being
  buffered.  Depending upon the feature class and GeoWorkspace
  coordinate systems selected, it is possible for the shape of the
  buffer zone to appear slightly distorted (an oval instead of a
  circle).  This will likely be most discernible when producing buffer
  zones around point features.  In order to minimize the amount of
  distortion that may occur in buffer zone output shapes, it is
  recommended that the coordinates systems of the feature class and
  GeoWorkspace match.
- The **Buffer Zone** command produces a buffer zone boundary that is a
  stroked arc or series of linear segments.  Since a stroked arc is an
  approximation of a true arc, a small zone of error occurs for each
  segment of the stroked arc - the area between where the stroked arc is
  actually drawn and where a true arc would be drawn.  Should any
  features or portions of features fall into these small zones of error,
  they would fall outside of the buffer zone boundary when they would
  normally be inside the buffer zone.
- Accurate distance measurements on buffer zones can be accomplished by
  changing the measurement interpretation setting on the **Units and
  Formats ([Units and Formats Tab in GeoMedia Professional and GeoMedia
  Advantage](units_and_formats_tab_gmp.htm "Units and Formats Tab in GeoMedia Professional and GeoMedia Advantage"){#h130833
  .jumptemplate target="_self"}, [Units and Formats Tab in GeoMedia
  Essentials and GeoMedia
  Viewer](units_and_formats_tab_gmv.htm "Units and Formats Tab in GeoMedia Essentials and GeoMedia Viewer"){#h130833
  .jumptemplate target="_self"})** tab of the **GeoWorkspace Coordinate
  System** dialog to the **True (spheroidal)** option.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Analyzing Data](131873.htm){target="_self"}                          |
|                                                                       |
| [Queries](131874.htm){target="_self"}                                 |
|                                                                       |
| [Functional Attributes](131903.htm){target="_self"}                   |
|                                                                       |
| [Thematic Displays](131909.htm){target="_self"}                       |
|                                                                       |
| [Linear Referencing](131914.htm){target="_self"}                      |
|                                                                       |
| [Spatial Models in GeoMedia](836023.htm){target="_self"}              |
+-----------------------------------------------------------------------+
