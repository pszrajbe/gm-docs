## Spatial Filter Options Dialog {#t131447 .heading2}

When you first define a spatial filter using the [Spatial
Filter](defining_and_managing_spatial_filters.htm "Defining and Managing Spatial Filters"){#h354581
.jumptemplate target="_self"} command, it takes the default filter
options. However, you can change these through the **Spatial Filter
Options** on the [Spatial Filter dockable
control](spatial_filter_dockable_control.htm "Spatial Filter Dockable Control"){#h131444
.jumptemplate target="_self"}. Use these options to control the behavior
of spatial filtering by setting the spatial operator, filter geometry,
map window display and fit, and display style.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The **Manage Data \> Outputs and
Exports \> Export to** commands always honor the default spatial filter
whether or not the feature(s) has been previously referenced by the
GeoWorkspace.

### Dialog Options {#dialog-options .heading3}

**Spatial operator -** Select one of the following spatial operators
from the list. These operators dictate the behavior of the features in
relation to the filter boundary. This field is enabled except when the
active filter is a user-named spatial filter, in which case the spatial
filter has a built-in operator that you cannot override. Default spatial
operator is **Inside**.

- **Coarse Overlap**
- **Entirely Inside**
- **Inside**
- **Overlap**

**Filter by**

**Geometry extent (MBR) -** Use the MBR (minimum bounding rectangle) of
the defined geometry as the filter. This option is faster because
filtering is not unnecessarily bogged down by very complex area
definitions.

**Actual geometry -** Use the actual filter geometry as the filter. This
default selection is more precise.

**Automatically fit filter in -** Check to enable the **Map window**
list and to automatically fit the selected map window with the MBR value
of the active spatial filter. Default is unchecked. Enabled only when at
least one map window exists in the GeoWorkspace.

**Map window -** Select an available map window name from this list of
all available map window names in the GeoWorkspace. Enabled only when
**Automatically fit filter in** is selected and at least one map window
exists in the GeoWorkspace.

**Display filter -** Display the currently active filter in the active
map window at all times. Default is checked.

**Style -** Open the [Select
Style](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
.jumptemplate target="_self"} dialog to change the area style used to
display the active filter in the active map window.
