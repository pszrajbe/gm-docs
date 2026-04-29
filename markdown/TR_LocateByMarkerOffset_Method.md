# LocationByMarkerOffset Method

### Description

Given LRSKeys values, a MarkerName, and a MarkerOffset, the
**LocationByMarkerOffset** method finds the appropriate LRS feature and
calculates a point on that feature determined by the marker name and
offset. The point is returned in the **OutputPoints** property.

### Syntax

object.**LocationByMarkerOffset(*LRSKeys, MarkerName, MarkerOffset*)**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

**LRSKeys**

***I/O***: Input ***R/O***: Required ***DataType***: Read/Write Variant
String \[VC++\], String \[VB\], Variant \[ASP\], when there is only one
key field. Read/Write Safe array of Variants or Strings \[VC++\], Array
of Strings \[VB\], Array of Variants \[ASP\], when there are multiple
key fields.\
***Description***:

**MarkerName**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***:

**MarkerOffset**

***I/O***: Input ***R/O***: Required ***DataType***: Double\
***Description***:

### Remarks

Once all of the appropriate properties have been set, this method
triggers the **LRSPrecisionLocationService** to perform its calculations
and output the results. If an error occurs or the location is not found
on the LRS, an exception is raised. LRSKeys is a safearray of strings.
