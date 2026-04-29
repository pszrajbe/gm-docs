# IsTransformationValid Method

### Description

The **IsTransformationValid** method validates whether a proposed
transformation can be performed by the user-supplied transformation
object. If the transformation is possible, this method returns a Boolean
**True** value. If the transformation is not possible, this method
returns a Boolean **False** value.

### Syntax

object.**IsTransformationValid(*InputPointType, OutputPointType,
TransDirection, IsValid*)**

### Elements

object

Required. The **IGMUserSuppliedTransformation** interface.

**InputPointType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Point type from the *USTPointConstants* enumeration
for the points to transform.

[![](list.gif){border="0" width="12" height="11"}](US_untitled.htm)
Select to display values for this argument.

**OutputPointType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Point type from the *USTPointConstants* enumeration
for the transformed points.

[![](list.gif){border="0" width="12" height="11"}](US_untitled.htm)
Select to display values for this argument.

**TransDirection**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Transformation direction from the
*USTDirectionConstants* enumeration.

[![](list.gif){border="0" width="12"
height="11"}](US_untitled00000005.htm) Select to display values for this
argument.

**IsValid**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Boolean flag indicating if the given transformation
is valid. If this value is **True**, the transformation is valid.

### Remarks

When the input and output point types are different, the TransDirection
argument may be considered redundant by some algorithms. However, all
three input arguments will be supplied in GeoMedia usage of
user-supplied transformations. GeoMedia uses this method to evaluate the
capabilities of a user-supplied transformation with regard to what types
of points may be transformed and in what direction the transformation(s)
may be performed.
