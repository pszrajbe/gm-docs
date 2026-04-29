## Export to MapInfo Interchange Format Dialog Box {#t131491 .heading2}

Select **Manage Data \> Outputs and Exports \> Export to \> MapInfo
Interchange Format** to open this dialog box. This dialog box lets you
select the feature class or query to export and the MapInfo file into
which the data will be exported.

### Dialog Box Options {#dialog-box-options .heading3}

**Features to export**\
 \
Specify the feature class or query that will be exported to a MapInfo
file.\
 \
**Export to**\
 \
Specify the name of the file that the data will be exported to. Type the
name or select one using the **Browse** button. Enter a new name to
create a new MapInfo file, or select an existing MapInfo file which the
data will overwrite.

**Export geometry data in**

**Geographic coordinates**

Select to export using the geographic coordinates (base storage type
Geographic in terms of a horizontal storage unit of 1 decimal degree
using geodetic datum WGS84 with no shifts).

**GeoWorkspace coordinates**

Select to export the geometry data using the GeoWorkspace coordinates.
 If you select this option and your GeoWorkspace was set to a different
coordinate system during the export process, you must enter the correct
coordinate system information in the **.mif** file before importing it
into MapInfo. **Export to MapInfo Interchange Format** in such a case
creates a GeoMedia **.csf** file containing the coordinate system
information of the exported data with the same root name as the output
**.mif** file, which you can use as a reference when creating the
coordinate system entry in the **.mif** file.  See MapInfo documentation
for information on the **.mif** format and how to populate the
coordinate system information.
