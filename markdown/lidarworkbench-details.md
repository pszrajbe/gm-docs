### Elevation Workbench {#t367341 .heading3}

On the **Grid** tab, in the **Analysis** panel, click **Elevation
Workbench**.

The **Elevation Workbench** command allows you to view and analyze
elevation files interactively and to save results to a Study Area. For
those users wishing to process large collections of elevation data, it
is recommended that the **[Create Elevation
Footprints](CreateElevationFootprints-Details.htm "Create Elevation Footprints"){#h447886
.jumptemplate target="_self"}** command be used in tandem with the
**Elevation Workbench** command. These commands effectively streamline
the import and processing and ultimately provide the user with greater
flexibility and scalability. The **Elevation Workbench** command allows
the user to define a set of processing steps to be performed on a
collection of elevation files. The processing steps are chained together
in memory such that that only the final result is written to disk.

To use this command, select the command and then select one or more
elevation footprints to work with in the GeoMedia map window.  On the
**Elevation Workbench** dialog box, select the **Tools \> Source Data \>
Load from Selected Footprints** command to load the elevation data into
the command.  Then you can use a built-in suite of commands to process
the elevation data. When a desirable result is achieved, you can save
individual layers to a new Study Area.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Before using the **Elevation
Workbench** command, it is recommended that you disable the warehouse
caching option to avoid potentially incorrect results. The warehouse
caching option is found on the **Manage Data \> Warehouse Connection \>
Properties** dialog. Make sure that the **Enable feature caching** check
box is unchecked.

### Inputs {#inputs .heading3}

The **Elevation Workbench** command accepts a selection of elevation
file footprint features as input. These footprint features must contain
a text attribute with a file path moniker for the command to recognize
them as valid input.  

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you do not have any elevation
footprints, use the **[Create Elevation
Footprints](CreateElevationFootprints-Details.htm "Create Elevation Footprints"){#h447886_2
.jumptemplate target="_self"}** command or the **[LAS Files to Feature
Class](lasfilestofeatureclass-details.htm "LAS Files to Feature Class"){#h449228
.jumptemplate target="_self"}** command to create these. The **Create
Elevation Footprints** command supports LAS- and LAZ-formatted files,
and the **LAS Files to Feature Class** command supports LAS-formatted
files. All of the selected footprints must be in the same coordinate
system.

The **Elevation Workbench** also allows you to select an elevation
workbench process chain XML file, which contains input file and workflow
information.

### Results {#results .heading3}

The **Elevation Workbench** command outputs one or more Grid Analysis
layers to a temporary Study Area while processing is taking place. When
processing is complete and you are content with the results, you can
choose to save your layers to a new Study Area and/or save the
processing chain to an XML file for use in future sessions to process
the same or a different dataset.

### Details {#details .heading3}

[File menu](file_menu.htm "File Menu Options"){#h368110 .jumptemplate
target="_self"}

[Tools menu](tools_menu_options.htm "Tools Menu"){#h368111 .jumptemplate
target="_self"}

**Process chain**

Click on a step in the processing chain to select a layer.  The selected
layer is shown in the top row of the list view. Once you have clicked
inside the list, you can also use the arrow keys on the keyboard to
select a layer.  If you do not select a layer, the last layer in the
process chain is selected automatically, and this is indicated by
brackets around the layer name.  If you have already selected a layer,
adding another layer does not override the selection.  If you remove a
layer, the last layer in the process chain becomes the default
selection.  If you click a blank row, the last layer is automatically
selected.  To re-order the process chain, you can drag-and-drop layers,
or use the up/down arrow buttons.  To see the properties of a layer, you
can double click the layer or click **Properties**.  To delete a
selected layer, you can press the **DELETE** key or click **Remove**.

To rename a layer, click to select the layer and then click again and
type the new name.  You can use the Properties of each step in the chain
to rename the layer, except for the **Source Elevation Data** step,
which you can rename only in the process chain list.

![light_bulb_icon](light_bulb_icon.png){#f769381_2
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you display the properties for
the currently selected layer and select a different source layer, the
source layer will be moved directly below the source layer specified.

**Refresh**

Clicking **Refresh** executes the processing chain up to the selected
layer and displays it in the active GeoMedia map window.  When you click
**Refresh** for a layer, it creates a temporary Study Area named
**Temporary Elevation Workbench Data**, if a Study Area by that name
does not already exist.  If a Study Area by that name already exists, it
is deleted; however, if only minor changes have occurred, the Study Area
is not deleted, but the existing layers are deleted.  If you rename the
temporary Study Area, the next time you click **Refresh**, the command
will generate a new temporary study area to work with.  This is, in
effect, an alternate way of saving **Elevation Workbench** results.  If
you have a Study Area by the name of Temporary Elevation Workbench Data
at the time you exit the command, if it contains any Grid Analysis
layers that do not belong to the **Elevation** **Workbench** command
(that is, Grid Analysis layers that you generated), a confirmation
dialog box will display before the temporary Study Area is deleted.

You can use other Grid Analysis commands to interact with and run
analysis on the temporary data.

**Remove**

Clicking **Remove** or pressing the **Delete** key removes the selected
layer from the process chain.  The last layer automatically becomes the
selected layer.  If you delete the **Source Elevation Data** step, the
entire process chain is deleted.

**Properties**

Displays a dialog box on which you can view and manipulate the
properties of a selected layer in the process chain.  (Double clicking a
layer in the process chain serves the same function.)

**Up/Down Arrow Keys**

Moves the selected layer up/down in the process chain.  The arrow keys
are enabled only when there are three or more layers in the process
chain.

**Precision**

Specify the output precision for any raster layer generated by the
**Elevation Workbench** command.  For example, if you enter a value of
1.0, output values are rounded to the nearest multiple of 1.  If you
input a value of 0.1, output values are rounded to the nearest tenth.
 The default precision value is 1.0.  See the [Output
Precision](outputprecision.htm "Output Precision"){#h367534
.jumptemplate target="_self"} table for more information.

### Workflow Examples {#workflow-examples .heading3}

### [Creating a DEM Using the Elevation Workbench Example](lidar_workbench_-_example.htm "Creating a DEM Using the Elevation Workbench Example"){#h368112 .jumptemplate target="_self"} {#creating-a-dem-using-the-elevation-workbench-example .heading3}

### [Using LiDAR Generated Surfaces in GeoMedia 3D Example](using_lidar_generated_surfaces_in_geomedia_3d.htm "Using LiDAR Generated Surfaces in GeoMedia 3D Example"){#h467515 .jumptemplate target="_self"} {#using-lidar-generated-surfaces-in-geomedia-3d-example .heading3}
