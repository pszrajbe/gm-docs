# GetFace Method

### Description

The **GetFace** method returns the **TopoFace** associated with a given
index.

### Syntax

object.**GetFace(*index*)**

### Elements

**object**

Required. The **TopoSystem** object.

**index**

***I/O:*** Input ***R/O***: Required ***DataType***: long\
***Description***: The *index* must be in the range from 0 to the value
that is returned by the **FaceCount** property.

### Return Value

***DataType***: **TopoFace**\*\
***Description:*** See [**TopoFace**](TO_TopoFace_Object.htm) Object.

### Remarks

The special case of face 0 (the unbounded face) is covered in the
**TopoFace** object.
