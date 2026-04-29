# BlockName Property

### Description

The **BlockName** property specifies the block name to be used when
exporting point features as blocks. This can be the name of the block
from either the specified output file (in append mode) or from the
specified block drawing file. If the specified block name appears in
both the specified block drawing file and the output file, the block
from the output file is used.

If the block name is set as *DWGFilename*, the specified block drawing
file is exported as a single block definition in the output drawing file
and all the point features are exported as instances of this block. If
the block drawing file already contains a block with the name
*DWGFilename*, then the block name listed refers to the block within the
file and not the entire drawing file. Note that if the *DWGFilename*
exceeds a length of 26 characters, it is truncated to 26 characters. All
of the special characters within the *DWGFilename* that are not allowed
for a block name (such as the space character \' \') are replaced with
an underscore character \'\_\'.This ensures the uniqueness of the block
names in the output drawing file. The service object raises an error if
the block name does not exist in the specified block drawing file and in
the output file (in append mode).

### Syntax

object.**BlockName**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Variant (VT_BSTR)

### Remarks

The default value is VT_NULL.
