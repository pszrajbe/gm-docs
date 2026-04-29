# ResourceFileName Property

### Description

The **ResourceFileName** property specifies the name of the MicroStation
resource (.*rsc*) file to be used when exporting symbol and text
elements. When a font name is specified to the service, the service
obtains the font information for that font name using the resource file
and the IGDSK font utilities.

### Syntax

object.**ResourceFileName**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write BSTR

### Remarks

The default value is NULL.
