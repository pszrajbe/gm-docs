# Show Method

### Description

The **Show** method invokes the control for use.

### Syntax

object.**Show( )**

### Elements

**object**

Required. The **GMDefCoordSystemControl** object.

### Return Value

***DataType***: Long\
***Description***: One of the values of the GMDefCoordSystemConstants
module:

- *gmOkUnchanged* - 0
- *gmOkEssentiallyChanged* - 1
- *gmCancel* - 2
- *gmFailure* - 3
- *gmOkUnessentiallyChanged* - 4

### Remarks

If the **CoordSystem** has not been set, *gmFailure* is returned. If the
**UnitsOfMeasure** has not been set, and either the Storage Space or
Units and Formats tabs are enabled, *gmFailure* is returned.
