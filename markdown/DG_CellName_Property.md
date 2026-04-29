# CellName Property

### Description

The **CellName** property specifies the cell name to be used when
exporting point features as cells. The length of the cell name is
limited to 6 characters only. This can be the name of either a shared
cell definition (Type34) from the specified output file, or a Type1 cell
from the specified cell library file. Valid alphanumeric characters are
as follows:

- A through Z (note that this is not case sensitive)
- zero (0) through nine (9)
- dollar (\$)
- period (.)
- underscore ( \_ )

The service object raises an error in the following cases:

- Cell name contains invalid characters.
- Cell name length exceeds 6 characters.
- Cell name does not exist in the specified cell library, and no
  matching cell definition exists in the output file.

### Syntax

object.**CellName**

### Elements

**object**

Required. The **ExportToDesignFileService** object.

### DataType

Read-Only Variant (VT_BSTR)

### Remarks

The default value is VT_NULL.
