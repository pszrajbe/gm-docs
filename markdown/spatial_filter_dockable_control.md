## Spatial Filter Dockable Control {#t131445 .heading2}

The **[Spatial
Filter](defining_and_managing_spatial_filters.htm "Defining and Managing Spatial Filters"){#h354581
.jumptemplate target="_self"}** command lets you define filters, alter
filter options, set the active filter, and manage named filters through
the **Spatial Filter** dockable control.  This control displays the name
of the currently active spatial filter (if any) in a read-only field and
contains command buttons for defining and managing spatial filters.
 Whenever you open a select **Manage Data \> Warehouses \> Spatial
Filter \> Spatial Filter**, this control is displayed.

### Options {#options .heading3}

**Spatial Filter Name**

Displays the current active filter name (if any).  This is a read-only
field.

**Fit Spatial Filter**

Click to fit the active map window with the minimum bounding rectangle
value of the active filter.  This button is enabled only if there is an
active filter and a map window is active.

**Spatial Filter Options**

Click to open the **[Spatial Filter
Options](spatial_filter_options_dialog_box.htm "Spatial Filter Options Dialog"){#h131446
.jumptemplate target="_self"}** dialog box and to set the spatial
operator, how the filter geometry is defined, where the filter will be
fit, whether to display the filter in all map windows, and to set the
user style for the display filter.

**Named Spatial Filters**

Click to open the **[Named Spatial
Filters](named_spatial_filters_dialog_box.htm "Named Spatial Filters Dialog Box"){#h131448
.jumptemplate target="_self"}** dialog box, from which you can choose an
existing named spatial filter as the active filter, name the active
filter for later use, and delete a previously named filter.

**Select Reference Features**

Click to open the **[Select Reference
Features](select_reference_features_dialog_box.htm "Select Reference Features Dialog Box"){#h131452
.jumptemplate target="_self"}** dialog box, from which you can select
one or more features from a reference feature class and select to have
their geometry (merged geometry in the case of multiple feature
geometries) used as a spatial filter.

**Select Set**

Click to create the filter geometry from a select set created by any
type of selection you choose to use (click, fence drag in map window,
data window, and so forth).  The bounding polygon of image features may
be used as a spatial filter with this method.  The command creates the
filter geometry from the select set and performs the filtering.  To
create the final filter geometry, feature geometries that are not areas
or images are first discarded.  Then if the number of geometries
remaining is more than one, a single geometry is created by merging the
remaining geometries in the select set.  In case the final geometry
(single or merged) does not contain area geometries, the command
displays an error message.

**Active Map Window Extent**

Click to perform filtering by taking the current map window extent as
the filter geometry for the filter.

**Rectangular Fence**

Click to activate the **[Place Rectangular
Fence](placing_a_rectangular_fence.htm "Placing a Rectangular Fence"){#h131454
.jumptemplate target="_self"}** command and to define a rectangular
fence for the filter.

**Polygonal Fence**

Click to activate the **[Place Polygonal
Fence](placing_a_polygonal_fence.htm "Placing a Polygonal Fence"){#h131456
.jumptemplate target="_self"}** command and to define a polygonal fence
for the filter.

**Circular Fence**

Click to activate the **[Place Circular
Fence](placing_a_circular_fence.htm "Placing a Circular Fence"){#h131458
.jumptemplate target="_self"}** command and to define a circular fence
for the filter.

**Remove Filter**

Click to remove an existing filter.  This button is enabled only if
there is an active filter.
