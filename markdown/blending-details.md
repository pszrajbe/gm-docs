#### Blending {#t367356 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Visualization \>
Blending.**

The **Blending** command is used to create, preview, and save blended
grid layer views and blending configurations.

A blended grid layer view begins with a set of grid layers selected from
the active Study Area, and arranged in an ordered \"stack.\" The
position in the stacking order, the blending mode (i.e., color mixing),
opacity, brightness, and contrast of each layer can be set, and the
effect on the blended view displayed in the preview window. A legend
view window for each layer allows access to the [Legend
format](legendwindow-details.htm#o371831 "Legend Formatting Options"){#h371922
.jumptemplate target="_self"} context menu, and allows either permanent
or temporary editing of layer colors and zone groupings.

The blended view can combine visual features and information from all
the layers that contribute to it. In a typical blending application, an
aerial photograph could be blended with a shaded relief model and a
colored Digital Elevation Model (DEM) to create a result that
communicates, in a single view, land use, terrain, and elevation
information.

The blended view can be flattened and saved as a grid layer. The
blending configuration - a list of the the component layers, their
stacking order and visual parameters - can also be saved as a .gbc (Grid
Analysis Blending Configuration) file, and then reloaded in the future
to recreate or modify the blending.

### Inputs {#inputs .heading3}

The **Blending** command takes as input one or more grid layers from the
currently active Study Area.

Alternatively, a blending configuration file (.gbc file) can be loaded.
This replicates the conditions for a specific blended view by adding
grid layers to the stack and assigning viewing parameters to them.

### Results {#results .heading3}

The **Blending** command can produce two different types of result: a
blended view **Result layer** and a blending configuration ( .gbc) file.

The blended view **Result layer** is a grid layer that provides the
visual effect of blending the input layers. This layer is intended only
for visualization. The numerical values of the **Result layer** have no
analytical significance, and cannot be used meaningfully in grid
analysis.

The blending configuration file, a text file with the extension .gbc,
contains information about the component layers, their stacking order,
and visual parameters. When a .gbc file is loaded in the Blending
dialog, the conditions for the specific blended view are replicated.

### Details {#details .heading3}

Three tabs, the **Layers** tab, the **Legend** tab, and the **Settings**
tab, provide controls to manipulate grid layers and layer attributes.

A field at the top of each tab indicates which layer is active; the
controls available in the tabs are always applied to the active layer.
To make a layer active, select it from the drop-down list associated
with the active layer field, or, in the **Layers** tab, click to select
the layer name in the layer list.

[Blending Layers Tab](372271.htm "Blending Layers Tab"){#h372273
.jumptemplate target="_self"}

[Blending Legend Tab](372274.htm "Blending Legend Tab"){#h372276
.jumptemplate target="_self"}

[Blending Settings Tab](372277.htm "Blending Settings Tab"){#h372278
.jumptemplate target="_self"}

### The Preview Area {#the-preview-area .heading3}

The Preview area on the right side of the dialog box displays the
blended view. As changes are made to the component layers, and to the
blending modes applied to those layers, these changes will be reflected
in the Preview area.

The Preview area has controls to manipulate the view. These are:

- **Zoom in**: click to increase the view magnification.
- **Zoom out**: click to decrease the view magnification.
- **Pan**: click to toggle the **Pan** tool on and off. When the **Pan**
  tool is on, the view can be moved within the window by clicking and
  dragging.
- **Refresh**: click to refresh the view.
- **Rulers toggle**: click to turn the map rulers on or off. The rulers
  display the units of the coordinate system of the current Study Area
  and its layers.
- **Zoom ratio**: this button displays the current magnification level
  (zoom ratio) of the view. Click to display a drop-down list of all
  possible zoom ratios. Choose a zoom level to change the magnification
  level of the view.

### Saving and Loading a Blending Configuration File {#saving-and-loading-a-blending-configuration-file .heading3}

A blending configuration file allows users to save and reload all the
components of a view, rather than having to reconstruct these elements.
To save a blending configuration file once the desired blended view has
been constructed, click **Save** in the Blending Configuration File
frame, and specify a location and file name.

Loading a blending configuration file produces, in one step, the
conditions used to create a specific blended view. To load a blending
configuration file, click **Load** , navigate to the location of the
blending configuration file, and select the desired .gbc file. The
**Layers** list will be populated, and each layer will have the saved
blending and visual parameters.

[Blending Examples](blending-examples.htm "Blending Examples"){#h368175
.jumptemplate target="_self"}
