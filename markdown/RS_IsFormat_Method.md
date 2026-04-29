# IsFormat Method

### Description

The **IsFormat** method compares an image file to a specified format
type and returns an integer value indicating the result of the
comparison. If the image file is of the specified format type, this
method returns a value of 1; otherwise, it returns a value of 0.

### Syntax

object.**IsFormat(*formatType*)**

### Elements

**object**

Required. The **RasterPropertiesService** object.

**formatType**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The format type to compare to the image file.

[![](list.gif){border="0" width="12"
height="11"}](RS_untitled00000109.htm) Select to display values for this
argument.

### Return Value

***DataType:*** Integer\
***Description:*** A numeric value indicating if the specified image
file is of the same format type as the format type to which it is
compared. If this value is 1, the file is of the specified format.

### Remarks
