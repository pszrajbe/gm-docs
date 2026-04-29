## Import Catalog Records Dialog Box {#t131839 .heading2}

This dialog box appears when you select the **[Import Catalog
Records](importing_catalog_records.htm "Importing Catalog Records"){#h131840
.jumptemplate target="_self"}** command, and it allows you to specify
information about the catalog records to be imported.

### Dialog Box Options {#dialog-box-options .heading3}

**Catalog records to import**

Select the files containing the geospatial metadata that are to be
imported to a catalog.  The default file type to be imported is GCE.
 You can view all files by selecting that option from the **Files of
type** drop-down list.

**Location of files**

Specify the location from which the import files will be read.  Type the
location or use the **Browse** button to open the **[Browse for
Folder](browse_for_folder_dialog_box.htm "Browse for Folder Dialog Box"){#h130918
.jumptemplate target="_self"}** dialog box and to select the source
folder.

**Available files**

Displays the list of files (filtered by the **Files of type** option)
that are present in the folder specified in the **Location of files to
import** field.  Select one or more files by clicking in the check
box(es).

**Select All**

Click to select all files for import.

**Unselect All**

Click to unselect all files that are selected in the **Available files**
list.

**Import format**

Select the format of the imported files from the four option buttons.
 The formats can be **TXT (FGDC)**, **GCE**, **XML FGDC**, or **XML
ISO**.

**Files of type**

Apply a filter on the list of files displayed in the **Available files**
list box. Based on the selected import format, the filter would be the
selected format or All files.

**Target catalog**

Select one of the catalogs into which you want the geospatial metadata
imported.  This drop-down list is populated with all the catalogs in the
GeoWorkspace that are either in the closed state or opened in read-write
mode.  If the catalog connection is not open, the command will attempt
to open the connection.

**Apply**

Select to import the geospatial metadata from the selected source
file(s) to the selected catalog.  The target catalog connection will be
opened if it is in closed state and will prompt for a password in the
case of an ODBC catalog.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  If the selected format is **ISO
(XML)**, the input *xml* files that are well-formed will be transformed
using XSLT into FGDC XML, and then they will be imported. ISO-defined
content elements will be transformed to semantically equivalent FGDC
content elements to the extent possible during the process of XSLT
transformation.  Input ISO XML data must contain
*MD_identificationinfo.CI_Citation.title* if they are to be imported.
 An error message will be written into the Import summary log file, and
no record will be created, if *MD_identificationinfo.CI_Citation.title*
is null/empty.
