# DefaultZ Property

### Description

The **DefaultZ** property specifies a default elevation value for
coordinates. Otherwise, the Map View generates events with a Z
coordinate of zero. When the Map View gets a window mouse event it
overrides the Z coordinate with the **DefaultZ** property value.
Subsequent Map Windows, created with the **NewMapWindow** method, use
the default Z value.

The default value of **DefaultZ** property is zero.

### Syntax

object.**DefaultZ**

### Elements

**object**

Required. The **GMMapview** object.

### DataType

Read-Write Double

### Remarks

It is assumed that the units of the input value for **DefaultZ**
property are the same as the height units of the coordinate system
associated with the Map View. Also, the **DefaultZ** property is
persistable.
