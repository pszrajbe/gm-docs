# DisplayUpdateInterval Property

### Description

The **DisplayUpdateInterval** property specifies the delay in
milliseconds between intermittent display updates. This value is used by
the display renderer to force a refresh of the view at the specified
interval.

### Syntax

object.**DisplayUpdateInterval Property**

### Elements

**object**

Required. The **GMMapview** object.

### DataType

Read-write Long

### Remarks

The valid range is 0 to 10000. The default value is 300 and is specified
in the example registry entry below. This property is used to override
this default value.

Example:

HKLM\\SOFTWARE\\Intergraph\\GeoMedia
Professional\\13.00\\DisplayPathway\\GDI\\Mapview\\"
DisplayUpdateInterval"
