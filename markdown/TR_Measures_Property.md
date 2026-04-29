# OutputMeasures Property

### Description

The **OutputMeasures** property gets an array of distance values for the
located LRS features, which is the result of calling the
**LocationByPoint** method.

### Syntax

object.**OutputMeasures**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read-Only Array of Doubles

### Remarks

Populated by the service when the **LocationbyPoint** method is called.
The unit of this value will be determined by the **LRSMeasureUnit**
property. The number of measure values is equal to the count of
**OutputPoints**.
