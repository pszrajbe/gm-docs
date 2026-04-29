# Format Property

### Description

The **Format** property specifies the format to which the catalog record
must be exported.

### Syntax

object.**Format**

### Elements

**object**

Required. The **ExportCatalogRecordService** object.

### DataType

Read-Write *enumCatalogExportFormat*

### Remarks

This property is required. The default value is *gmccExportFormatGCE*.
*enumCatalogExportFormat* is an enum that specifies the metadata format
of exported file, as follows:

- *gmccExportFormatGCE* = 1 //GeomediaCatalogExchange format
- *gmccExportFormatTXT* = 2 // Text format
- *gmccExportFormatFGDCXML* = 3 //XML format compatible to FGDC
- *gmccExportFormatHTML*= 4 //HTML format
