# CellLibraryFileName Property

### Description

The **CellLibraryFileName** property specifies the name of the
MicroStation cell library (.*cel*) file name to be used when exporting
point features.

If the dimensionality of the specified cell library file is higher than
the dimensionality of the output file, the service object raises an
error. However, it is permissible to place a cell from a 2D cell library
in a 3D design output file.

### Syntax

object.**CellLibraryFileName**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Write BSTR

### Remarks

The default value is NULL.
