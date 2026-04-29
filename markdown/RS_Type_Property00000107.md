# Type Property

### Description

The **Type Property** returns the file type of a specified image file.

### Syntax

object.**Type**

### Elements

**object**

Required. The **RasterPropertiesService** object.

### DataType

Read-only String

### Remarks

The applicability of other **RasterPropertiesService** methods and
properties is dependent on the file type. For example, the
**GetMatrixByHeaderTransformation** method is only applicable to
INGR-type files. Therefore, the **Type** property could be used to apply
the **GetMatrixByHeaderTransformation** method to the applicable image
files.
