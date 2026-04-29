## Named Spatial Filters Dialog Box {#t131449 .heading2}

**Named Spatial Filters** from the **[Spatial
Filter](spatial_filter_dockable_control.htm "Spatial Filter Dockable Control"){#h131444
.jumptemplate target="_self"}** [dockable
control](spatial_filter_dockable_control.htm "Spatial Filter Dockable Control"){#h131444_2
.jumptemplate target="_self"} lets you choose an existing named spatial
filter as the active filter, rename the active filter for later use, and
delete previously named filters, by using the **Named Spatial Filters**
dialog box.

### Dialog Box Options {#dialog-box-options .heading3}

**Active filter**

Displays the name of the active filter.  This is a read-only field.

**Name**

Click to open the **[Name Spatial
Filter](name_legendrename_legend_dialog_.htm "Name/Rename Dialog Box"){#h131450
.jumptemplate target="_self"}** dialog box.  This button is enabled only
if there is an active filter and if the active filter is not already a
user-named filter (that is, not a filter with one of the software\'s
system-generated names).

**Named filters**

Select a filter from the list of names of all the GeoWorkspace spatial
filters except the active filter.  The default spatial filter name is
**SpatialFilter\<***n***\>**, where *n* is a number determined at
runtime to guarantee uniqueness. You can select a filter from this list
to perform filtering with the geometry and spatial operator of the
selected item by clicking **Apply** or by double clicking on the item;
the filter definitions of the selected items are then displayed on the
active map window.

**Apply**

Click to perform filtering with the filter geometry and spatial operator
of the selected item from the **Named filters** list box.  The **Filter
by geometry extent** and **Spatial operator settings** on the **[Spatial
Filter
Options](spatial_filter_options_dialog_box.htm "Spatial Filter Options Dialog"){#h131446
.jumptemplate target="_self"}** dialog box are ignored.

**Delete**

Click to delete the selected spatial filter(s).  This button is enabled
if one or more items are selected in the **Named filters** list box.
 Deleting a spatial filter will not affect any existing legend entries,
data windows, or queries.
