# AttributeExportMode Property

### Description

The **AttributeExportMode** property specifies whether or not the
service object needs to export attribute information. By default, the
service object does not export attribute information. The following
constants are defined for this property: *gmExACADNoAttributes*: 0 For
no attribute export; *gmExACADAttributesAsExtendedData*: 1 For exporting
attributes as extended data to the
entities;*gmExACADAttributesAsBlockAttributes*: 2 For exporting
attributes as block attributes (TAGs). The default value is
*gmExACADNoAttributes*.

### Syntax

object.**AttributeExportMode**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Write long

### Remarks
