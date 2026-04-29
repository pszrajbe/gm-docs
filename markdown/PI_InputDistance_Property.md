# InputDistance Property

### Description

The **InputDistance** property sets or gets the string that contains the
distance for the buffer or buffers around the features in the input
recordset.

### Syntax

object.**InputDistance**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write String

### Remarks

This property is required before the **OutputRecordset** can be
referenced if the **DistanceType** is *gmbdConstant*. The format of the
string is "begin distance value":"end distance value";"next begin
distance value":"next end distance value," and so forth. The colon and
semicolon are fixed delimiters. Each distance value must be a number in
"General Format" with a decimal point (if any) of ".", and without any
regional formatting variations. Custom commands and applications can use
the Str() function to generate these strings. This syntax provides the
user with the ability to create stacks or rings about the input
geometry.

Example: 0:100.8;100.8:300.23;300.23:500 would create 3 buffer zones
around the geometry. The first would be 0 meters to 100.8 meters, the
second would be 100.8 meters to 300.23 meters, and the third would be
300.23 meters to 500 meters.

The distance values must use the same units of measure as the
geometry\'s coordinate system and are assumed to be "True" distances
rather than "Projected" distances. The bufferzones are generated in an
equidistant projection, with the projection origin set to the centroid
of the MBR of the geometry in order to minimize distortion of the
bufferzones.

Positive distance values indicate that bufferzones are to be generated
as external area geometries. Negative distance values for area
geometries indicate that bufferzones are to be generated internal to the
area geometry. A negative distance for point and linear geometries
indicates that output records will not be generated for these
geometries.

For area geometries, if the "begin distance value" is omitted, the
resulting bufferzone will not have a hole; that is, its interior will
include the entire interior of the original area. However, if a "begin
distance value" is provided, the resulting bufferzone is given a hole
defined by a bufferzone at the given distance around the original area.
A "begin distance value" of zero will create a ring in which the hole is
the original area.

A new row in the output recordset will be created for each range.

Stacks and rings are generated in the order in which their distance
values appear in the distance string. To order with smaller stacks
visually "on top of" larger stacks in the display, specify the larger
stack distance first. The order in which the "begin distance value" and
the "end distance value" are provided is immaterial.
