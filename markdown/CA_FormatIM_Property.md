# Format Property

### Description

The **Format** property specifies the format of the metadata in the
input file.

### Syntax

object.**Format**

### Elements

**object**

Required. The **ImportCatalogRecordService** object.

### DataType

Read-Write *enumCatalogImportFormat*

### Remarks

This property is required. There is no default value.

The format is an enum to specify the metadata format of imported file.

- *gmccImportFormatGCE* = 1 //GeoMediaCatalogExchange format
- *gmccImportFormatTXT* = 2 // Text format
- *gmccImportFormatFGDCXML* = 3 //XML format compatible to FGDC
