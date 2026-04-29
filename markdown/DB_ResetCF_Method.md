# Reset Method

### Description

The **Reset** method resets all iterators into their beginning
positions.

### Syntax

object.**Reset( )**

### Elements

**object**

Required. The **IGMCustomFunctionPackage** interface.

### Remarks

This method is used for clearing the internal state of functions to be
used for the next group mechanism. For example, the function COUNT
resets its internal variable to a 0 value. Single functions delegate
this reset to input parameters.
