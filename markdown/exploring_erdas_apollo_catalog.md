#### Exploring ERDAS APOLLO Catalog {#t608494 .heading4}

**ERDAS APOLLO Catalog Explorer** allows you to perform the following:

- Search on data in an ERDAS APOLLO server catalog using text, advanced,
  temporal, and spatial criteria
- View the searched catalogs in a detailed view, grid view, and
  thumbnail view
- Load an image described by a catalog record to the active GeoMedia map
  window either through the FILEURI reference or though the WMS
  endpoint.
- Load vector data described by a catalog record to the active GeoMedia
  map window through the WMS endpoint.
- View index metadata that describes selected catalog records

To use this command, an ERDAS APOLLO catalog connection must exist in
the open GeoWorkspace.

The **ERDAS APOLLO Catalog Explorer** dialog box has three sections, as
follows:

1.  The top-left section allows you to define the text search criteria
    and to perform advanced searches, including temporal searches. In
    addition, it displays spatial search parameters (the bounding box
    extent and the EPSG code), and it allows you to select a spatial
    operator.
2.  The top-right section allows you to define the spatial search
    criteria on the selected base map.
3.  The bottom section allows you to view the catalog records displayed
    as the results of a search. The bottom section also has right-click
    menu commands that allow you to add to your active map window the
    image or feature data associated with a selected catalog record, and
    to view index metadata of selected catalog records.

### Working with ERDAS APOLLO Catalog Explorer {#working-with-erdas-apollo-catalog-explorer .heading3}

You can define the criteria for searching in an ERDAS APOLLO catalog by
performing: a *text* search, an *advanced text* search, a *spatial*
search, and a *temporal* search. After you have defined the criteria,
you click **Search** to execute the search on the APOLLO server and
display the results in the **View** section at the bottom of the dialog
box.

#### Text Search {#text-search .heading4}

To define a text search, you type in the **Keywords** field in the
top-left of the dialog box any of the values matching Name, Title,
Abstract, and Tags fields stored in the catalog universe. You can use
one or multiple keywords separated by a comma.

#### Advanced Text Search {#advanced-text-search .heading4}

To define an advanced text search, you click **Advanced** in the
**Search** box to display the **Advanced Search** dialog box, which
allows you to select the appropriate attributes, operators, and high/low
values for the advanced search. This kind of search allows you to frame
an advanced query on queryable metadata elements to enhance the search
capability.

![Advanced search 0](o437653.png){#f437653
.hgdalloutputslinkedgeomediatemplate height="299" width="531" vspace="0"
hspace="0" align="bottom" border="0"}

The **Attribute** drop-down list contains all the supported queryable
metadata elements available for framing an advanced query, including
those available for temporal querying.

No attribute can be added twice to a filter. If you try to add a second
attribute, a message is shown asking you to either overwrite or to
dismiss the present add operation. If an attribute already exists in a
filter and you select the same attribute again, the **Operator** and
**Value** fields populate the corresponding values already existing in
the filter.

The **Operator** drop-down list contains all the operators that the
selected queryable element supports.

The **Value** control changes depending on the selected attribute,
either a read-write field or a drop-down list. If the selected attribute
is **Title**, **Name**, **Description**, **Identifier**, or **ID**, the
**Value** field is to key in the value.

If the selected attribute is **WMS Enabled** or **WCS Enabled**, a
drop-down list is displayed with true and false values.

If the selected attribute is **Registration Date**, **Temporal Extent
Start Date**, **Creation Date**, **Acquisition Date**, **Modified
Date**, or **Temporal Extent End Date**, a date picker control is
displayed for the value.

If the selected operator is **Interval**, two calendar controls for the
**Low** and **High** fields are provided for the two values.

Clicking **Add** displays the defined search in the **Filter** field.
You can frame any number of queries by clicking **Add**. In addition,
you can directly enter multiple queries in the **Filter** field without
clicking **Add** by separating each query clause with a delimiter.

Clicking **OK** validates the contents of the **Filter** field, forms
the advanced search, and closes the dialog box. You can then directly
perform the search by clicking **Search**, or further define the search
by providing keywords or spatial extent before clicking **Search**.

**Cancel** closes the dialog box without saving the advanced search
criteria.

**Clear** clears the contents of the **Filter** box so you can frame
another advanced search.

#### Temporal Search {#temporal-search .heading4}

A temporal search allows to you choose dates for which to search catalog
records. This type of search is simply an optional type of an advanced
search. However, for a temporal search you select temporal attributes
and their corresponding operators and values.

The types of dates on which you can perform a temporal search are the
following:

**Registration date** -- Date when the data (described by a catalog
record) was registered in the ERDAS APOLLO catalog.

**Creation date** -- Date when the data was created.

**Modification date** -- Date when the data was last modified.

**Acquisition date** -- Date when the data was acquired.

**Temporal Extent** -- Beginning and end dates of the temporal extent
for which you want to search. This returns results whose temporal extent
intersects the temporal extent bounded by the two dates provided.

These types of dates correspond to the following options in the
**Attribute** drop-down list includes: **Registration Date**, **Creation
Date**, **Modification Date**, **Acquisition Date**, **Temporal Extent
Start Date**, and **Temporal Extent End Date**.

The **Operator** drop-down list includes the following operators for a
temporal search: **LessThan** and **NotEqual**.

#### Spatial Search {#spatial-search .heading4}

A spatial search results in catalog records whose footprint falls within
the bounding box extent that you define. This type of search is limited
to catalog records associated with imagery data (data sets and
aggregates). After performing a spatial search the resulting foot print
is again displayed on base map when a record is selected from the search
results.

![Spatial Search](o441944.png){#f441944
.hgdalloutputslinkedgeomediatemplate height="313" width="581" vspace="0"
hspace="0" align="bottom" border="0"}

To define a spatial search, you do the following:

- Select the appropriate feature class to be displayed in the map
  control from the **Select base map** drop-down list of feature classes
  available in the GeoWorkspace.

- Adjust the map display with the map navigation controls to the left of
  the map. These controls allow you to zoom in/out, pan, display the
  full map extent, and draw the bounding box extent.

- Define the bounding box extent of the region that you want to search,
  which displays the four coordinates of the selected bounding box in
  the read-only **Bounding Box** fields and the **EPSG code**, which is
  defaulted to 4326. In addition, you can select an appropriate spatial
  operator for the spatial search criteria from the **Spatial operator**
  drop-down list, either **Intersect** or **Within**.

  ![BB new](o437660.png){#f437660 .hgdalloutputslinkedgeomediatemplate
  height="175" width="311" vspace="0" hspace="0" align="bottom"
  border="0"}

### Performing a Search and Viewing Results {#performing-a-search-and-viewing-results .heading3}

Upon clicking **Search**, the results of your text, advanced, temporal,
or spatial search are displayed in the bottom of the dialog box. The
results include only the catalog records of type *Datasets*. In other
words, the search includes only those catalog records that have images
associated with them. The maximum number of results in each search is
guided by the registry value of the *MaximumApolloResults* key under the
*PreferenceSet* registry key of the product.

From GeoMedia 2014 onwards, if the query is performed on an ERDAS APOLLO
server of Version 2014 or above, the results will include both image and
feature data sets. In other words, the search will include the catalog
records that have images or features associated with them.

Search depends on the APOLLO connection information and APOLLO Server
Version information that is already saved as a property in the
propertyset in the GeoWorkspace when **ERDAS APOLLO Catalog Connection**
command was previously executed. The command can handle the
GeoWorkspaces that were saved in GeoMedia 2013 or later. APOLLO Server
Version information is available only in GeoWorkspaces that are saved in
GeoMedia 2014. In absence of the version information, the command would
query on the APOLLO server and save the version information that is
obtained for later use.

A log file is produced only when there is a file by the name
*GMAPOLLO.log* in the system *temp* folder, when the search happens on
the APOLLO server. The log file contains the start time, request and the
time request sent, the time when the response is received, and end time.

The results navigation control displays the total number of records and
allows you to navigate through the number of results listed in the
**View** section by clicking the forward and backward arrows. By
default, the number of results per page is 30, but you can change this
value through the registry. The registry value, *ResultsPerPage* is
created under the *PreferenceSet* registry key of the product.

![results navigator](o430002.png){#f430002
.hgdalloutputslinkedgeomediatemplate height="30" width="189" vspace="0"
hspace="0" align="bottom" border="0"}

By default, the number of results per page is 10. You can change this
value through the registry. The registry values
(*ResultsPerPageDetailed*, *ResultsPerPageGrid*, and
*ResultsPerPageThumbnail*) are created under the *PreferenceSet*
registry key of the product.

The associated foot print of a record is displayed on base map when a
record is selected from search results.

![BB record](o437661.png){#f437661 .hgdalloutputslinkedgeomediatemplate
height="757" width="971" vspace="0" hspace="0" align="bottom"
border="0"}

You can display the search results in a **Detailed** view, a **Grid**
view, or a **Thumbnail** view by selecting the appropriate one from the
**View** drop-down list.

![View](o441946.png){#f441946 .hgdalloutputslinkedgeomediatemplate
height="73" width="159" vspace="0" hspace="0" align="bottom" border="0"}

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can adjust the size of the
results section vertically and adjust cells of the results view
vertically and horizontally by using the splitter control on top of this
section. Also, hovering your mouse over a lengthy text element displays
the complete text on a tooltip.

The following are examples of these three views:

#### Detailed View {#detailed-view .heading4}

This view displays the resulting catalog records with details and a
thumbnail of the image identified with the catalog record.

The catalog records may contain the following details:

**Name** -- Displays the name assigned to the database.

**Title** -- Displays the title assigned to the data set.

**Description** -- Displays the format of the data contained in the data
set.

**Keywords** -- Displays a comma-separated list of words that help to
describe the data set. These words can be used to help the system return
this data set in response to relevant searches.

**Access** -- Displays the service with the imagery.

**Acquisition Date** (*imagery records only*) -- Displays the date and
time when the data was acquired, for example, 2004-11-23 21:00:48Z. The
date and time are shown in UTC format, which is commonly referred to as
Zulu (Z) time in aviation.

**Source Format** (*feature records only*) -- Displays the source format
of the data set.

**SRS** -- Displays the Spatial Reference System for the data set.

**Extents** -- Displays the extent of the record image.

In the detailed view, the attributes displayed are limited to these
attributes. A splitter control allows you to expand and contract the
cells either vertically or horizontally. In addition, a tooltip is
displayed when you hover the mouse hover over a lengthy text element.

![Detailed View 2014](o544517.png){#f544517
.hgdalloutputslinkedgeomediatemplate height="324" width="850" vspace="0"
hspace="0" align="bottom" border="0"}

#### Grid View {#grid-view .heading4}

This view displays the resulting catalog records in a grid without a
thumbnail of the image associated with the catalog. In the grid view,
all the attributes are displayed. A splitter control allows you to
expand and contract the cells either vertically or horizontally. In
addition, a tooltip is displayed when you hover the mouse over a lengthy
text element.

As the grid can show catalog records of type imagery and vector data
sets, the field names are common for both vector and imagery catalog
records. In cases where a particular field is irrelevant to a type of
record, the field value is left blank. For example, for a catalog record
of type imagery, *NumberOfFeatures,* *AttributeDefinitions,* and
*SourceFormat* columns *'*would be left blank.

![Grid View 2014](o547654.png){#f547654
.hgdalloutputslinkedgeomediatemplate height="327" width="852" vspace="0"
hspace="0" align="bottom" border="0"}

#### Thumbnail View {#thumbnail-view .heading4}

This view displays only thumbnails associated with the query results.
Upon resizing the dialog box, the thumbnails adjust based on form size.
Even a single thumbnail can be resized for a better view. Hovering your
cursor over a thumbnail displays a tooltip containing the name of the
catalog record.

![Thumb](o441953.png){#f441953 .hgdalloutputslinkedgeomediatemplate
height="366" width="951" vspace="0" hspace="0" align="bottom"
border="0"}

### Adding the Data Associated with the Selected Catalog to the Active Map Window {#adding-the-data-associated-with-the-selected-catalog-to-the-active-map-window .heading3}

You can add the data associated with the selected catalog record to your
active map window by selecting the **Add WMS to Map, Add Image to Map**,
or **Add Features to Map** commands from the menu displayed when you
right click on a catalog record in the **View** section.

![ACERtClkMenu](o604248.png){#f604248
.hgdalloutputslinkedgeomediatemplate height="92" width="185" vspace="0"
hspace="0" align="bottom" border="0"}

**Add WMS to Map**

Choose this command if the catalog record serves a WMS end point.

For EPSG codes not supported by GeoMedia, you need to create the
EPSG\<code\> csf file in the *\\Common
Files\\Intergraph\\GeoMedia\\Program\\EPSG* folder. An error is
displayed when adding the WMS layer if the EPSG\<code\>.csf is not
found.

**Add Image to Map**

Choose this command if the catalog record references a file on disk and
you have access to read the file.

**Add Features to Map**

Choose this command if the catalog record references features that can
be served through a GeoMedia data server and if you have read access to
the data source. Selecting this command uses the source format property
of the catalog to determine the GeoMedia data server to use. For
example, if the source format is \"shp\", the ArcView data server is
used. A GeoMedia Connection is established to the data source, if one is
not already available, and a legend entry is added to the active map
window. The style for the legend entry will be the APOLLO catalog
item\'s default style.

### Viewing Index Metadata {#viewing-index-metadata .heading3}

You can display the full index metadata that describes selected catalog
record by selecting the **View Index Metadata** command from the menu
displayed when you right click on a catalog in the **View** section. The
metadata is displayed in the in the **View Index Metadata** dialog box
in a simple grid view. You can select multiple records in the results
grid and can view the index metadata of those records in this dialog
box. You can resize the columns for better visibility of the record
fields, and a tooltip is displayed when you hover the mouse hover over a
lengthy text element. The index metadata fields in the **View Index
Metadata** dialog box are the same for vector and image data sets. If a
field is irrelevant to either the vector or the imagery data set, the
value against the filed are left blank.

All the fields of the index metadata are displayed as row headers in the
grid. Selected catalog record names are displayed as column herders.
Each column represents each record and displays the corresponding
information of selected records\' index metadata. If you select multiple
records for viewing metadata, all the records\' index metadata will be
displayed in columns. By default you can view the index metadata of five
records. If you want to see more records, a registry key
*MaximumMetadataColumns* is provided for you to change the default
value. You can change this value through the registry. The registry
value, *MaximumMetadataColumns* is created under the *PreferenceSet*
registry key of the product.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} **Number of Features**,
**Attributes**, and **Source Format** rows are populated for vector
records but blank for imagery records.

![View Index Metadata New](o549409.png){#f878108
.hgdalloutputslinkedgeomediatemplate height="1020" width="777"
vspace="0" hspace="0" align="bottom" border="0"}

``` preformatted-small
```

![View Index Metadata 2nd New](o549411.png){#f878112
.hgdalloutputslinkedgeomediatemplate height="166" width="822" vspace="0"
hspace="0" align="bottom" border="0"}

To explore an ERDAS APOLLO catalog:

1.  Select **Manage Data \> Catalogs \> APOLLO Explorer** to open the
    **[ERDAS APOLLO Catalog
    Explorer](erdas_apollo_catalog_explorer_dialog_box.htm "ERDAS APOLLO Catalog Explorer Dialog Box"){#h433672
    .jumptemplate target="_self"}** dialog box.

    For a text search, type your search criteria in the **Keywords**
    field in the text search section.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} If you use multiple
    keywords, they must be separated by a comma (`,`{.monospacebold}).

    OR

    For a spatial search:

    1.  Select the appropriate base map from the **Base map** drop-down
        list in the spatial search section. (The base maps listed are
        part of GeoMedia warehouse connections.)
    2.  Use the map navigation controls to display the appropriate
        search area.
    3.  Use the **Bounding Extent** command to draw the extent of the
        spatial criteria.
    4.  Select an appropriate operator from the **Spatial operator**
        drop-down list.

2.  Click **Search** to perform the catalog search and to display the
    results.

3.  Select any appropriate view from the **View** drop-down list.

4.  *Optional:* Select **Add to Active Map Window** from the right-click
    menu to add the image associated with the selected catalog record to
    the active map window.

5.  *Optional:* Select **View Index Metadata** from the right-click menu
    to display the full index metadata of the selected catalog record in
    the **[View Index
    Metadata](453650.htm "View Index Metadata Dialog Box"){#h453651
    .jumptemplate target="_self"}** dialog box.

``` preformatted-small
```

To perform an advanced text search:

1.  Select **Manage Data \> Catalogs \> APOLLO Explorer** to open the
    **[ERDAS APOLLO Catalog
    Explorer](erdas_apollo_catalog_explorer_dialog_box.htm "ERDAS APOLLO Catalog Explorer Dialog Box"){#h433672_2
    .jumptemplate target="_self"}** dialog box.

2.  Click **Advanced** to open the **[Advanced
    Search](advanced_search_dialog_box.htm "Advanced Search Dialog Box"){#h433090
    .jumptemplate target="_self"}** dialog box.

3.  Select appropriate values from the **Attribute** and **Operator**
    drop-down lists, type or select the appropriate value in the
    **Value** field (or in the **Low** and **High** fields for an
    *interval* operator), and then click **Add** to display the search
    query in the **Filter** box.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} You can optionally
    perform a temporal search by selecting the appropriate temporal
    attributes and corresponding attributes and values.

4.  Further define the search if necessary, and then/or click **OK** to
    close the dialog box.

5.  *Optional:* Further define the search by providing **Keywords** and
    spatial extent.

6.  Click **Search** to perform the catalog search and to display the
    results.

``` preformatted-small
```
