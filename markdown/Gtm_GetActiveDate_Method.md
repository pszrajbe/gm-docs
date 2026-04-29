# GetActiveDate Method

### Description

The **GetActiveDate** method returns the active temporal date of the GTM
session.

### Syntax

object.**GetActiveDate( )**

### Elements

**object**

Required. The **Transaction** object.

### Return Value

***DataType:*** Variant\
***Description:*** The value of the active temporal date display data.

### Remarks

Use the Format statement to obtain the time and date portions from the
variant data type. See the example. Calls to **GetActiveDate** following
a call to **SetActiveRevisionSet** will return an empty string.

If there is no active date, the method returns a NULL.
