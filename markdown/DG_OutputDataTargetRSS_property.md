# OutputDataTarget Property

### Description

The **OutputDataTarget** property outputs the GeoRSS GML data.

### Syntax

**object.OutputDataTarget** = \"C:\\GeoRSS.xml\"

or

**object.OutputDataTarget** = objXMLDOM

### Elements

**object**

Required. The **ExportToGeoRSSService** object.

### DataType

Read-Write Variant

### Remarks

Required. This can be a file name or a custom object that supports
persistence. Any custom COM object that supports QueryInterface for
IStream, IPersistStream, or IPersistStreamInit can also be provided
here. If the file already exists, it is overwritten.
