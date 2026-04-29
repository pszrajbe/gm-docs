#### Model Parameters Dialog {#t733829 .heading4}

Enter the inputs required to run the spatial model. After you enter the
parameters and click **OK**, the spatial model processing starts. The
results of **Run Spatial Model** command are displayed in the
GeoWorkspace.

**Input parameters** - List of input parameters required to run the
spatial model. The names and data types of the parameters in this list
are found within the spatial model file specified on the [Run Spatial
Model](run_spatial_model_dialog.htm "Run Spatial Model Dialog"){#h733836
.jumptemplate target="_self"} dialog. The values for each of the input
parameters must be provided to run the spatial model.

If features are an input, then the browse dialog presents the standard
GeoMedia treeview allowing selection of features from the GeoWorkspace.

If raster is an input, then the browse dialog presents the standard
GeoMedia file browser allowing selection of a raster file.

Required parameters are indicated by an asterisk at the end of the label
for each parameter, whereas optional parameters are not. Default values
and lists of valid values for parameters are found within the spatial
model file specified on the Run Spatial Model dialog.

**Results** - List of output results that are the result of a spatial
model execution. The names and default values in this list are the
display names provided in the spatial model file specified on the Run
Spatial Model dialog for each output result. Use these names or enter
new names to create the result features associated with the spatial
model name in the GeoWorkspace. If there are no output results specified
for the spatial model, a message to this effect is displayed. In this
case, no spatial model results are presented within the GeoWorkspace.

**Run Asynchronously** - Toggles the run mode of the spatial model. If
checked, the dialog is dismissed and the model is run in the background.
Separate action is required to display the results once the run is
complete. If left unchecked, the model runs synchronously meaning no
other work can be done until the model completes. In this case any
graphic features or raster results are automatically added to the active
map window and nongraphic features are added to a new data window.
