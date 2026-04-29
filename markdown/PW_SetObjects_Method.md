# SetObjects Method

### Description

The **SetObjects** method provides the way by which the metadata object
(with which the control works) can be passed to the control. For some
controls, it may be possible to handle multiple objects of the specific
metadata type, so passing multiple objects is an option.

### Syntax

object.**SetObjects(*vObjects*)**

### Elements

**object**

Required. The **GDefinitionControl** interface.

**vObjects**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: A variant containing a single object (VT_DISPATCH) to
be edited or an array of objects if the definition control can handle
it.

### Remarks
