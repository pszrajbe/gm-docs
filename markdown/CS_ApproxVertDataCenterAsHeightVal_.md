# ApproxVertDataCenterAsHeightVal Property

### Description

The **ApproxVertDataCenterAsHeightVal** property sets or gets the
approximate vertical data center defined as a height value (in meters).

### Syntax

object.**ApproxVertDataCenterAsHeightVal**

### Elements

**object**

Required. The **CoordSystem** object.

### DataType

Read-write Double

### Remarks

One use of the **ApproxVertDataCenterAsHeightVal** property might be in
the case of geometries constrained to integer storage. In this case, the
property performs a vertical (rigid) shift of the data, such that the
approximate vertical data center falls at the center of the integer
storage Z-range.

Changing the approximate vertical data center resolution after
coordinate data has been collected for persistent storage invalidates
subsequent coordinate system operations and many operations dependent on
the coordinate system (such as measurement).

For more information on formatting and parsing height values see the
[**UnitAndFormatSpec**](CS_UnitAndFormatSpec_Object.htm) object.
