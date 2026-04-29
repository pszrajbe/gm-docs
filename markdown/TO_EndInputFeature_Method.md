# EndInputFeature Method

### Description

The **EndInputFeature** method marks the end of the current input
feature.

### Syntax

object.**EndInputFeature()**

### Elements

**object**

Required. The **TopoFactory** object.

### Remarks

This method throws an error if there is not a feature already "in
progress" (i.e., if **BeginInputFeature** has not been previously
called).
