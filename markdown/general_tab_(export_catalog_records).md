## General Tab (Export Catalog Records) {#t131846 .heading2}

The **Export Catalog Records** dialog box appears when you select the
**[Export Catalog
Records](exporting_catalog_records.htm "Exporting Catalog Records"){#h131844
.jumptemplate target="_self"}** command, and it allows you to specify
information about the catalog records to be exported.  Use the
**General** tab to specify information about the catalog records to be
exported.

### Dialog Box Options {#dialog-box-options .heading3}

**Catalog records to export**

Select the catalog and catalog records containing the geospatial
metadata that are to be exported.

**Catalog**

Select from the drop-down list of all the catalogs in the GeoWorkspace
from which metadata is to be exported.  When you  select a catalog, a
connection is made to the catalog if it is not already open (that is,
the catalog connection is opened *on- demand* by the command but not
during the GeoWorkspace load).  You can select one of the open catalogs
from which metadata is to be exported.

**Records**

Displays all the catalog  records from the selected catalog.  The
catalog records are listed alphabetically by title .  Select one or more
catalog records for export.

**Select All**

Click to select all catalog records for export.

**Unselect All**

Click to unselect any selected catalog records.

**Export format**

Select the export format to which the selected catalog records are to be
exported.  There are five export options:  **HTML**, **TXT (FGDC)**,
**GCE**, **XML (FGDC)**, and **XML (ISO)**.  **GCE** is selected by
default.

**Location of exported files**

Specify the location where the exported files will be saved.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Some users map network drives to
their machines with the possibility of remapping in the future. If this
applies to you, you may want to use a UNC (Universal Naming Convention)
pathname (for example, *\\\\gisdataserver\\metadata\\smmsdata.mdb*) as
opposed to placing a drive letter in the path. Using a UNC, you would
not have to re-attach to the database should you remap.

**Export folder**

Specify the destination folder.  By default, the export folder is set to
the *\\Catalogs* subfolder of the user-defined *\\Warehouses* folder.
 You can type the folder name into the text box or use the **Browse**
button to select the destination folder.

**Apply**

Click to export the selected catalog records and to store the files in
the destination folder.  This button is enabled when one or more catalog
records are selected, an export format is selected, and a destination
folder is specified for the export files.  The exported file name is
*\<Record title\>.\<export file type\>* except in the situation where
the title of the exported record consists of invalid characters for file
naming in Windows, in which case the invalid characters are replaced
with an underscore (\_).
