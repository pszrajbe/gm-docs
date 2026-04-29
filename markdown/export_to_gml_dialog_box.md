## Export to GML Dialog Box {#t131487 .heading2}

Select **Manage Data \> Outputs and Exports [\> Export to \>
GML](exporting_to_gml.htm "Exporting to GML"){#h131488 .jumptemplate
target="_self"}** to open the **Export to GML** dialog box. This dialog
box lets you select the sets of features to export, the target
coordinate system, the export files, and other export options.

### Dialog Box Options {#dialog-box-options .heading3}

**Features to export**

Displays the sets of features available to export.  Check the check box
beside an entry to indicate that the entry will be exported when you
click **Apply.**   Note that if set of features contains images, and if
the image record set contains other attribute/geometry fields, then
those will be exported but the image geometry field will not.

**Target Coordinate System**

**Use GeoWorkspace coordinate system**

Select to export the data in the GeoWorkspace coordinate system.  The
default state of this option to use the GeoWorkspace coordinate system
as the target coordinate system depends on GRS and the GeoWorkspace
coordinate system.  This option is enabled and selected if GRS returns a
valid ESPG code for the GeoWorkspace coordinate system, and the input
data is then transformed to this coordinate system as the data is
exported.  If GRS does not return a valid ESPG code, this option is
disabled, and you must use the second option.

**Use coordinate system file**

Select to transform the input data from the GeoWorkspace coordinate
system to the target coordinate system specified in the **Coordinate
system file** text box.  GRS reads the EPSG code automatically for a
given CSF file.  If GRS fails to read the ESPG code, then the coordinate
system file must be an EPSG-named coordinate system file, that is,
*EPSGxxxxx.csf*, where *xxxxx* can be any positive integer and must be
present in the *C:\\Program Files (x86)\\Common
Files\\Intergraph\\GeoMedia\\Program\\EPSG* folder.  The input data is
transformed to this coordinate system as the data is exported.  This
option is always enabled and is by default selected if GRS does not
return a valid SPG code for the GeoWorkspace coordinate system.

**Coordinate system file**

Displays the location and name of the coordinate system file to be used
as the output coordinate system for the export process.  The input data
is transformed to this coordinate system as the data is exported.  This
text box is enabled only when the **Use coordinate system file** option
is selected. You can type a file location and name into the text box or
use the **Browse** button to locate the file.

**Target EPSG code**

This read-only text box shows the EPSG code of the target coordinate
system.  If not EPSG code can be derived from the selected coordinate
system, **Undefined** is displayed in the text box.

**Export files**

**GML data file**

Type the location and name of the output GML data file, or use the
**Browse** button to locate the file.

**GML schema file**

Type the location and name of the output GML schema file, or use the
**Browse** button to locate the file.

**Export options**

**GML version**

Select the GML version from the drop-down list.  **GML 3.1.1** is the
default selection.

**Output namespace and prefix**

Type the namespace and prefix for the output GML data/schema file in the
following format: *xmlns:\<prefix\>='\<uri\>'*

**GML base schema**

Type the location and name of the GML base schema file, or use the
**Browse** button to locate the file.

**Bounding box per record**

Check to specify that a bounding box will be output for every record in
the output GML file.  This check box is unchecked by default.

**Preserve input field sequence**

Check to specify that the sequence of fields output in the GML
data/schema file will be the same as that of the input record set.  This
check box is unchecked by default.

**Export 3-D coordinates**

Check to specify that 3-D coordinates will be exported in the GML data
file.  This check box is unchecked by default.

**Swap coordinate order**

Check to reverse the order of the coordinate values during the export
process.
