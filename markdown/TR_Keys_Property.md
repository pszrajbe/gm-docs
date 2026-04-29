# OutputLRSKeys Property

### Description

The **OutputLRSKeys** property gets a two-dimensional safearray of
strings. The array is row major. Each row in the array contains the
LRSKey values for an LRS Location. The number of columns in the array
will be determined by the number of LRSKey fields defined for the
LRSRecordset.

### Syntax

object.**OutputLRSKeys**

### Elements

**object**

Required. The **LRSPrecisionLocationService** object.

### DataType

Read-Only Variant

### Remarks

Populated by the service when the **LocationByPoint** method is called.
