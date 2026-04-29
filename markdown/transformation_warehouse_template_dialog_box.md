###### Open Transformation Warehouse Template Dialog Box {#t342943 .heading6}

Use the **Open Transformation Warehouse Template** dialog box to import
a previously defined transformation warehouse and reuse its mappings and
transformations for other source and target connections.  Any
transformation warehouse whose output type is *Output to database* can
serve as a template.  By importing a transformation warehouse, the user
can ?reuse? the defined mappings and transformations with different data
connections.  Once imported, these mappings and transformations can be
modified and refined for the specific dataset.  Importing a
transformation warehouse is not supported for transformation warehouses
whose output type is *Export to files*.

### Dialog Box Options {#dialog-box-options .heading3}

**Look in**

Displays the drive and folder containing the file you want to open.  The
default location is initially the *Warehouses* folder, and then the last
selected transformation warehouse location is saved as a user
preference.

**Up One Level**

Accesses the parent folder.

**Create new folder**

Creates a new folder in the selected folder.

**Detail**

Displays a detailed view of the folder contents. The columns displayed
include Name, Size, Type, and Modified.

**List**

Lists the names of the files in columns.

**File name**

Specifies the name of the file you want to open.

**Files of type**

Specifies the type of files that you want to list.  The default is
**Transformation Warehouse Files** (*\*.dwt*).
