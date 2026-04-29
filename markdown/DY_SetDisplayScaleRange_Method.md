# SetDisplayScaleRange Method

### Description

The **SetDisplayScaleRange** method sets the scale range in which a
legend entry object\'s graphic entity displays.

### Syntax

object.**SetDisplayScaleRange(dMinimum, dMaximum)**

### Elements

**object**

Required. The **LegendEntry** object.

**dMinimum**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***: See Remarks.

**dMaximum**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***: See Remarks.

### Return Value

***DataType***: Nothing\
***Description***:

### Remarks

Constants:

- *gmlMinimumDisplayScale* - 1 - Minimum allowable display scale
- *gmlMaximumDisplayScale* - 1000000000 - Maximum allowable display
  scale

The method does not have an effect on any of the legend entries
underneath it. For example, if the display scale range method is set to
a smaller range than that of one of its sub-legend entries, the smaller
range will only be taken into account for the current legend entry and
not for its sub-legend entries. All sub-legend entries will display
using their display settings.
