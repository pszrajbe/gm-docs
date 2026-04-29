##### Defining a Tileset (Export to File) {#t342880 .heading5}

If your output type is *Export to file*, you can optionally define one
or more *tilesets* which will let you tile your data.

This tab lets you specify tileset area features from the source
connections that are used to clip the exported data into distinct files
when outputting to an export format.  A tileset is any area feature
class that has at least one text attribute. When a feature class is
exported using a tileset, it will first be clipped by the tileset
geometries, and then output to an export file that is named by using the
text attribute.

As an example, consider outputting a road network using county
boundaries as a tileset. You could name the tileset *Counties*, and
specify the *Counties* feature class as the tileset area feature. If
more than one geometry column exists for the feature class, you would
select which geometry column to use as the tileset boundaries. The
****Name Column**** specifies which text attribute is used to name the
output export files. In this case, COUNTY_NAME was chosen so that the
roads are split into files that are named after the counties in which
the roads reside.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> Utilities \> Schema Remodeler**.  The [Schema Remodeler
    dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.
3.  Define the source connection that contains the area feature to be
    used for the tileset.

### Procedure {#procedure .heading3}

1.  Select the ****Tilesets**** tab of the ****Schema Remodeler****
    dialog box.

    ![](o343047.png){#f343047 .hgdalloutputslinkedgeomediatemplate
    height="297" width="500" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  Provide a name for the tileset in the ****Name**** cell.

3.  Click in the ****Tileset Area Features**** cell for a drop-down list
    that displays all of the available area features that have at least
    one text attribute.  Select the appropriate area feature from this
    list.

4.  Click in the ****Geometry Column**** cell for a drop-down list that
    displays the names of the available geometry columns that can be
    used as the tileset boundaries.  Select the appropriate geometry
    column from this list.

5.  Click the ****Name Column**** cell for a drop-down list that
    displays the available text attributes that can be used to name the
    output export files.  Select the appropriate text attribute from
    this list.

6.  Specify an optional filter that reduces the features that are used
    as tiles.  The filter is a simple attribute filter (a \'where\'
    clause), which you can type into the ****Filter**** cell.  Note that
    the syntax of the \'where\' clause is not validated.

7.  Check the ****Clip First**** check box to indicate that the data is
    to be clipped *before* the transformations are applied.  This
    generally results in faster processing since the data is reduced
    before transforming.  When this option is not checked, the data is
    clipped last, after all of the transformations have been applied.

8.  [Save the
    changes](saving_changes_to_the_transformation_warehouse.htm "Saving Changes to the Transformation Warehouse"){#h343006
    .jumptemplate target="_self"} to the transformation warehouse.
