# GetDisplayScaleRange Method

### Description

The **GetDisplayScaleRange** method returns the scale range (minimum and
maximum scale) in which the **LegendEntry** object\'s graphic entity is
displayed.

### Syntax

object.**GetDisplayScaleRange(dMinimum, dMaximum)**

### Elements

**object**

Required. The **LegendEntry** object.

**dMinimum**

***I/O***: Output ***R/O***: Required ***DataType***: double\
***Description***: See Remarks.

**dMaximum**

***I/O***: Output ***R/O***: Required ***DataType***: double\
***Description***: See Remarks.

### Return Value

***DataType***: Nothing\
***Description***:

### Remarks

Constants:

- *gmlMinimumDisplayScale* - 1 - Minimum allowable display scale
- *gmlMaximumDisplayScale* - 1000000000 - Maximum allowable display
  scale
