# AppendGeneralAttribute Method

### Description

The **AppendGeneralAttribute** method is used to set the information on
the General tab. It is up to the command writer to fill in as much or as
little information as desired.

### Syntax

object.**AppendGeneralAttribute(*Name, Value*)**

### Elements

**object**

Required. The **GMProperties** object.

**Name**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description:***

**Value**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description:***

### Remarks

Call this method once for each general attribute name and value you wish
to appear on the General tab. The sequence in which they will appear as
rows on the General tab will be the same sequence of the method calls
(first call on first row, etc.)
