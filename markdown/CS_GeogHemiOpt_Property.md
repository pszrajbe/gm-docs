# GeogHemiOpt Property

### Description

The **GeogHemiOpt** property sets or gets the geographic hemisphere
option used in formatting and parsing geographic values and point
strings. This property specifies the sign conventions for the axes of
the geographic system of longitudes and latitudes used in the area being
mapped. A typical setting is longitude positive east, latitude positive
north.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**GeogHemiOpt**

### Elements

**object**

Required. The **UnitAndFormatSpec** object.

### DataType

Read-write Constant

### Remarks

The constant values *csghoPrefixHemisphereDesignator* and
*csghoAppendHemisphereDesignator* specify that the hemisphere will be
designated by a prefix or suffix character instead of the defaulting of
the positive direction. Using *csghoPrefixHemisphereDesignator* for
example, \"W100, N40\" indicates the location 100 degrees west of the
prime meridian and 40 degrees north of the equator when the default
geographic unit is degree.
