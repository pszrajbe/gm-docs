# Mode Property

### Description

The **Mode** property specifies the mode by which the data store is
opened.

### Syntax

object.**Mode**

### Elements

**object**

Required. The **LibraryConnection** object.

### DataType

Read-write long

### Remarks

*gmlcModeReadOnly* - 0 indicates that the library is opened in read-only
mode\
*gmlcnModeReadWrite* - 1 indicates that the library is opened in
read-write mode.

The default value for the mode is *gmlcModeReadWrite*.
