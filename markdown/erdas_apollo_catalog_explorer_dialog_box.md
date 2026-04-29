## ERDAS APOLLO Catalog Explorer Dialog Box {#t608468 .heading2}

The Manage Data \> Catalogs \> APOLLO Explorer command opens this dialog
box. The dialog box is divided into three sections: text search/spatial,
spatial search, and results.

![](17665.gif){#f17665 .alialloutputsgraphic height="14" width="35"
vspace="0" hspace="0" align="bottom" border="0"} This dialog box is
resizable.

### Dialog Box Options {#dialog-box-options .heading3}

#### Text Search {#text-search .heading4}

**Search**

**Keywords**

Enter one or multiple keywords separated by a comma
(`,`{.monospacebold}). This field has an auto-complete feature based on
previously entered keywords.

**Advanced**

Click to open the **[Advanced
Search](advanced_search_dialog_box.htm "Advanced Search Dialog Box"){#h445515
.jumptemplate target="_self"}** dialog box to define an advanced text
search. This dialog box also allows you to perform a temporal query.

**Bounding box**

Read-only **North**, **East**, **West**, and **South** fields displaying
the four coordinates selected on the base map with the **Bounding
Extent** command.

**EPSG code**

Read-only field displaying the EPSG code, whose default is 4326.

**Spatial operator**

Select the appropriate operator for the spatial search criteria from the
drop-down list, either **Intersect** or **Within**.

**Search**

Execute the search on the APOLLO server using the text, advanced,
temporal, or spatial criteria and displays the results in the **View**
section at the bottom of the dialog box. These results include only the
catalog records of type *Datasets*.

#### Spatial Search Section {#spatial-search-section .heading4}

**Select base map**

Select the appropriate feature class to be displayed in the map control
from the drop-down list of feature classes available in the
GeoWorkspace.

**Map Control**

Use the map navigation commands to adjust the map display and to define
the bounding box extent with the four coordinates to use as the spatial
criteria.

**Map Navigation Commands**

**Zoom In**

Click to zoom in on the map.

**Zoom Out**

Click to zoom out on the map.

**Pan**

Click to pan the map.

**Full Extent**

Click to display the full extent of the map (fit all).

**Bounding Extent**

Click to draw the bounding extent to use for the spatial search criteria
and to populate the **Bounding Box** fields with the identified
coordinates.

#### View Results Section {#view-results-section .heading4}

**View**

Select the appropriate results view from the drop-down list.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You can adjust the size of the
results section vertically and adjust the cells of the results views
vertically and horizontally by using the splitter control on top of this
section. Also, hovering your mouse over a lengthy text element displays
the complete text on a tooltip.

**Detailed**

Select this view to display the resulting catalog records with details.
For imagery records this view displays **Name**, **Title**,
**Description**, **Keywords**, **Access**, **SRS**, **Acquisition
Date**, and **Extents**. For vector records, this view displays
**Name**, **Title**, **Description**, **Keywords**, **Access**, **Source
Format**, **SRS**, and **Extents**.

In this view, the attributes displayed are limited to these attributes.
The splitter control allows you to expand and contract the cells either
vertically or horizontally. In addition, a tooltip is displayed when you
hover the mouse hover over a lengthy text element.

This view also shows a thumbnail of the image identified with the
catalog record. To view the results better, you can resize the dialog
box.

**Grid**

Select this view to display the resulting catalog records in a grid
without a thumbnail of the image associated with the catalog record. The
details displayed in the grid include but are not limited to **Title**,
**Name**, **Description**, **Keywords**, **SRS**, and **Extents**. In
this view, all the attributes are displayed. The splitter control allows
you to expand and contract the cells either vertically or horizontally.
In addition, a tooltip is displayed when you hover the mouse hover over
a lengthy text element.

**Thumbnail**

Select this view to display only thumbnails associated with the query
results. Upon resizing the dialog box, the thumbnails will adjust based
on form size. Even a single thumbnail can be resized for a better view.

**Results Navigation Control**

Select the forward or backward arrow to navigate through the number of
results listed in the **View** section. This control also displays the
total number of search results. By default, the number of results per
page is 30, but you can change this number from the registry. The
registry value, *ResultsPerPage* is created under the *PreferenceSet*
registry key of the product.

**Right-Click Menu**

Right click on a catalog record in the **View** section to display this
menu with the following commands:

**Add WMS to Map**

Click to add the data associated with the selected catalog record as a
WMS layer.

**Add Image to Map**

Click to add the image associated with the selected catalog record.

**Add Features to Map**

Click to add the features referenced in the selected catalog record,
using the corresponding GeoMedia data server. A GeoMedia connection is
established to the source data, if one is not already available, and a
legend entry is added to the active map window. The style for the legend
entry is the APOLLO catalog item's default style.

**View Index Metadata**

Click to display the full index metadata of the selected catalog record
in the **View Index Metadata** dialog box.

All the fields of the index metadata are displayed as row headers in the
grid. Selected catalog record names are displayed as column herders.
Each column represents each record and displays the corresponding
information of selected records\' index metadata. If you select multiple
records for viewing metadata, all the records\' index metadata will be
displayed in columns. By default you can view the index metadata of five
records. If you want to see more records, a registry key
"MaximumMetadataColumns" is provided for you to change the default
value.
