# GetMultiRevisionSets Method

### Description

The **GetMultiRevisionSets** method returns a variant array of strings
containing the revision set names used to define which versions of the
features are available in the *table_MW* view.

### Syntax

object.**GetMultiRevisionSets( )**

### Elements

**object**

Required. The **Transaction** object.

### Return Value

***DataType:*** Variant\
***Description:*** An array of strings that contain the names of the
revision sets that are currently being exposed through the view.

### Remarks

Use *UBound* and *LBound* to obtain the upper and lower bounds of the
array and to calculate the number of revision sets in the list. See the
example.

If there are no revision sets, the method returns a NULL.
