# MapView Property

### Description

The **MapView** property assigns or returns the **GMMapview** object for
the **GeometryDigitizeService** or **GeometryEditService** object. This
is the Map View from which geometry points are read and geometry is
rendered.

### Syntax

object.**MapView**

### Elements

**object**

Required. The **GeometryDigitizeService** or **GeometryEditService**
object.

### DataType

Read-write **GMMapview** object.

### Remarks

A **GMMapview** object must be assigned to the **MapView** property
before calling any of the other **GeometryDigitizeService** properties
or methods. Otherwise, an error results.
