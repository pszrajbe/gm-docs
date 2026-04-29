#### Defining an Area Filter {#t342868 .heading4}

The *SpatialFilter* feature class in the transformation warehouse is the
area feature class that is used for spatial filtering the source data.
 Each feature occurrence in this feature class is an optional filter
whose description attribute is displayed in the ****Area Filter****
tab\'s ****Area filter**** drop-down list.

Selecting the ****Launch GeoMedia Pro**** command button on the ****Area
Filter**** tab activates an instance of GeoMedia Pro with an active
connection to the transformation warehouse, and the *SpatialFilter*
feature class added to the legend entry.   You can add features to the
*SpatialFilter* feature class by using ****Vector \> Insert
Feature****.  Existing area features may be added to the *SpatialFilter*
feature class by using ****Vector \> Feature \> Change Feature Class****
as described below.

### Before You Begin {#before-you-begin .heading3}

This procedure assumes that you have already completed the following
steps:

1.  Start the Schema Remodeler utility by selecting **GeoMedia Desktop
    2023 \> \> Schema Remodeler** from **Start** menu.  The [Schema
    Remodeler dialog
    box](schema_remodeler_dialog_box.htm "Schema Remodeler Dialog"){#h342974
    .jumptemplate target="_self"} displays.
2.  Create or open a transformation warehouse.

### Procedure {#procedure .heading3}

1.  Select the [Area Filter
    tab](area_filter_tab.htm "Area Filter Tab"){#h342965 .jumptemplate
    target="_self"} of the ****Schema Remodeler**** dialog box.

    ![](o342987.png){#f342987 .hgdalloutputslinkedgeomediatemplate
    height="297" width="500" vspace="0" hspace="0" align="bottom"
    border="0"}

2.  On the ****Area Filter**** tab, click the ****Launch GeoMedia
    Pro**** button.

3.  In GeoMedia Pro, create a connection to *USSampleData.mdb* and add
    the ****States**** feature class to the legend.

4.  Select the state with STATE_NAME as Alabama and select ****Vecto r\>
    Feature \> Change feature class****.

5.  Select ****SpatialFilter**** as the target feature class.

6.  Check ****Copy values from matching attributes**** and uncheck
    ****Delete original feature****.

7.  Click ****OK****.

8.  Change the description of the area filter created above to
    ****AlabamaAreaFilter****.

    ![exclamation_point_icon](769380.png){#f769380
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} Other valid GeoMedia Pro
    workflows may be used to add area filters to the SpatialFilter
    feature class.  However, be careful to maintain the following
    definition for the SpatialFilter table, which is required in order
    for Schema Remodeler to properly recognize the filter:

    ID                       AUTONUMBER

    Description         TEXT(64)

    Geometry1         OLE Object

    Geometry1_SK   TEXT(15)

9.  Upon exiting GeoMedia Pro, the ****Area filter**** drop-down list of
    filters now contains ****AlabamaAreaFilter****.  

    ![exclamation_point_icon](769380.png){#f769380_1
    .embeddedgiffiletemplate height="32" width="32" vspace="0"
    hspace="0" align="bottom" border="0"} The Coordinate system type of
    the *SpatialFilter* is *Geographic*.  The *SpatialFilter* feature is
    transformed by Schema Remodeler to the coordinate system of the
    source data when it is applied.
