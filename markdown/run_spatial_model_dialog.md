#### Run Spatial Model Dialog {#t733828 .heading4}

Run a spatial model within GeoMedia using this dialog while a map window
is active. This dialog opens when you invoke the **Run Spatial Model**
command by selecting Analysis \> Run. After you specify the spatial
model file and other parameters, and click **OK** to run the spatial
model, you are then prompted to enter required model parameters and
choose how the model is to be run, on the [Model
Parameters](ModelParametersDialog.htm "Model Parameters Dialog"){#h733835
.jumptemplate target="_self"} dialog. This dialog opens when you select
**Analysis \> Run**. The results of **Run Spatial Model** command are
displayed in the GeoWorkspace.

**Spatial Model file -** Specify the spatial model file (GMDX). Enter
the full path to the file. Default location -
GeoWorkspaces\\SpatialModels folder.

**Browse** - Navigate to the file.

**Output Spatial Model name -** Initially filled in with the display
name provided within the spatial model itself, or the name of the GMDX
file if no display name is provided. Use this name or enter a new name
for the spatial model in the GeoWorkspace. The name given here is used
throughout GeoMedia as the name by which this particular run of this
model will be known. The same spatial model may be run multiple times
within a GeoWorkspace (for example with different model parameters), but
must have a unique name given here for each such case.

**Output Spatial Model description** - Initially filled in with the
description provided within the spatial model, if any. This description
is optional, but if provided, is shown as a tooltip in the Explorer
window when the cursor hovers over the spatial model name.

Upon OK, the Model Parameters dialog is displayed for collecting inputs
to run the model (if any), to allow naming of the output results (if
any), and to allow the choice of either synchronous or asynchronous run
of the model.
