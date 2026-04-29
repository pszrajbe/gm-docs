# NeatlineExtentType Property

### Description

The **NeatlineExtentType** property returns whether the neatline extents
are given in Geographic or Projected units.

### Syntax

object.**NeatlineExtentType**

### Elements

**object**

Required. The **LayoutWindowPlacementService** object.

### DataType

Read-only Long

### Remarks

The possible return values are 0 for projected and 1 for geographic as
defined in CSBaseStorageConstants. The return value will not be 2 for
geocentric since Geocentric coordinate systems are not supported for
cartographic grid generation. The default value is set during the
**LoadCartographicGridDefinition** method which loads an XML file.
