# Paste Method

### Description

The **Paste** method causes the contents of the clipboard to be pasted
into the selected cells of the specified DataView.

### Syntax

object.**Paste(*DataView*)**

### Elements

**object**

Required. The **ClipboardService** object.

**DataView**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: Pointer to a DataView object.

### Remarks

This method works only with a DataView. If any other type of argument is
passed in, an exception will be thrown. If there is no selection, or if
columns or rows are selected rather than cells, no data is pasted.

If one has copied data to the clipboard with the DataWindow column
headers, a check for these headers is done, and the headers are removed
before pasting the cell data back into the DataView.
