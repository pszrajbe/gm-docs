# Cut Method

### Description

The **Cut** method causes the values of the selected cells of the
specified DataView to be copied to the clipboard and removed from the
DataView (data values set to Null).

### Syntax

object.**Cut(*DataView*)**

### Elements

**object**

Required. The **ClipboardService** object.

**DataView**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: Pointer to a DataView object.

### Remarks

This method works only with a DataView. If any other type of argument is
passed in, an exception will be thrown. If there is no selection, no
information is put on the clipboard.
