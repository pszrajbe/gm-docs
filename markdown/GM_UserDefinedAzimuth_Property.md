# UserDefinedAzimuth Property

### Description

The **UserDefinedAzimuth** property determines if the north arrow uses a
user-specified azimuth or the azimuth derived from the coordinate
system. If this property is **True**, the north arrow uses a
user-supplied azimuth.

------------------------------------------------------------------------

**Note:** This property is **True** by default if no coordinate system
exists in the active Map View or if the referenced coordinate system
does not define geographic north. In either of these situations, the
default for the **NorthAzimuth** property is 0 degrees (north arrow
symbol pointing directly up).

------------------------------------------------------------------------

### Syntax

object.**UserDefinedAzimuth**

### Elements

**object**

Required. The **GMNorthArrow** object.

### DataType

Read-write Long

### Remarks

If the **UserDefinedAzimuth** property is **True**, use the
[**NorthAzimuth**](GM_NorthAzimuth_Property.htm) property to set the
orientation of the north arrow.
