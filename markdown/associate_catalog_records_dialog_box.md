## Associate Catalog Records Dialog Box {#t131851 .heading2}

When using the **[Associate Catalog
Records](associating_catalog_records.htm "Associating Catalog Records"){#h131852
.jumptemplate target="_self"}** command, this dialog box lets you
specify information for associating or disassociating a dataset to or
from a catalog record, lets you create a new catalog record, and lets
you update metadata elements of the catalog record by capturing relevant
information from an associated foreground layer.

### Dialog Box Options {#dialog-box-options .heading3}

**Available catalog records**

Displays all the catalog connections in the GeoWorkspace in the
collapsed mode.  When the user expands any catalog node, a connection is
made to the catalog if it is not already open (for example, the catalog
connection is opened **on- demand** by the command  but not during the
GeoWorkspace load).  The icon to the left of each record represents
whether or not the item is already associated with a feature class as
the foreground layer.  Select the catalog record to associate to the
dataset.

**New catalog record**

Select to open the **[New Catalog
Record](new_catalog_record_dialog_box.htm "New Catalog Record Dialog Box"){#h131853
.jumptemplate target="_self"}** dialog box to create a new catalog
record to associate to the dataset.

**Dataset associations**

**Foreground layer**

Select to make an association, disassociation, or capture to the
foreground layer.

**Feature class name**

Displays the feature class name of the dataset associated as the
foreground layer.

**Warehouse**

Displays the connection information of the dataset associated as the
foreground layer.

**Image file name**

Displays the name of the image file associated as the foreground layer.

**Image folder**

Displays the connection information of the image file associated as the
foreground layer.

**Background layer**

**Feature class name**

Displays the feature class name of the dataset associated as the
background layer.

**Warehouse**

Displays the connection information of the dataset associated as the
background layer.

**Image file name**

Displays the name of the image file associated as the background layer.

**Image folder**

Displays the connection information of the image file associated as the
background layer.

**Associate Feature Class**

When a catalog record of a catalog connection opened in read-write mode
is selected, click this button to open the **[Associate Feature
Class](associate_feature_class_dialog_box.htm "Associate Feature Class Dialog Box"){#h131855
.jumptemplate target="_self"}** dialog box and to associate the selected
record to a feature class.  This button is available for either the
foreground or background feature class options.

**Associate Image File**

When a catalog record of a catalog connection opened in read-write mode
is selected, click this button to open the **Associate Image File**
dialog box and to associate the selected record to an image file.  This
is available for either the foreground or background feature class
options.

**Disassociate**

When the **Foreground layer** option is checked and the selected catalog
record has a dataset associated as the foreground layer, click this
button to remove the current association to the catalog record.  This is
available for either the foreground or background feature class options.

**Capture**

When the selected catalog record has an associated foreground layer,
click this button to update the metadata elements of the catalog record
by capturing the relevant information from the associated foreground
layer.  Clicking this button also allows synchronizes the captured
metadata stored in the catalog to reflect changes to the associated
dataset in the foreground layer.  This can capture the bounding
coordinates, the entity and attribute information (including the
attribute description), and the point and vector object information.
 This button is available only for the foreground feature class options.

**View details**

Click to view the complete metadata content of the selected catalog
record.  This allows you to view the spatial data captured during the
capture operation.  This button is enabled when any catalog record is
selected whether it has an associated dataset or not.
