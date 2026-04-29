# TransformPoints Method

### Description

The **TransformPoints** method transforms coordinates according to the
capabilities of the user-supplied transformation object and the method's
arguments. The method returns the transformed coordinates using the same
array of points as used for input.

### Syntax

object.**TransformPoints(*InputPointType, OutputPointType,
TransDirection, Points*)**

### Elements

**object**

Required. The **IGMUserSuppliedTransformation** object.

**InputPointType**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Point type from the *USTPointConstants* enumeration
for the points to transform.

[![](list.gif){border="0" width="12" height="11"}](US_untitled.htm)
Select to display values for this argument.

**OutputPointType**

**I/O:** Input ***R/O:*** Required ***DataType:*** Constant\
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

**Points( )**

***I/O:*** Input/Output ***R/O:*** Required ***DataType:*** Variant
containing an Array of Doubles\
***Description:*** On Input, an array of points to be transformed. On
Output, the array of transformed points. The array is contained within a
Variant for compatibility with VB. Within this array, the coordinates
are laid out as (X1, Y1, Z1, X2, Y2, Z2, \..., Xn, Yn, Zn), where n =
the number of coordinate points.

------------------------------------------------------------------------

**Note:** The buffer serves as both input and output. That is, the
transformation is done "in place."

------------------------------------------------------------------------

### Remarks

The number of points being transformed may be determined by examining
the bounds of the array (which is a SafeArray) and dividing the
resulting count of Doubles by three.
