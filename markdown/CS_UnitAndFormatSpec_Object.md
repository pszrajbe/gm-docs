# UnitAndFormatSpec Object

### Description

The **UnitAndFormatSpec** object stores units and formatting
information. This object formats and parses value and point strings. A
value string is a string representing a single quantity like distance,
area, or longitude. A point string is a string representing a set of two
or more coordinates representing a single point.

Methods for the **UnitAndFormatSpec** object provide the following
capabilities:

- Format and parse a value string.
- Format and parse a point string.
- Return a point description.
- Copy the **UnitAndFormatSpec** object's definition into another
  existing **UnitAndFormatSpec** object.

Properties for the **UnitAndFormatSpec** object include the following
information:

- The units and precision for angles, area, bearing, distance,
  geocentric coordinates, paper coordinates, paper distance, time,
  volume, and Z-Height.
- The units, precision, geographic start direction, and direction of
  magnitude for azimuths.
- The units, precision, and display characteristics for heights.
- The units, precision, hemisphere designation, and geographic order for
  geographic coordinates.
- The units, precision, and projection quadrant designation for
  projection coordinates.
- The reference space in which measurements should be made.

The **UnitAndFormatSpec** object fires a **Change** event to notify
listeners of changes to its properties.

### Remarks

The methods for the **UnitAndFormatSpec** object that format or parse
strings use values without an appended-units alias. For example, if a
projected point string value contains X, Y, and height, it is presented
as "10, 20, 5"; however, the selected default units, "m, m, ft" are not
included in the string presentation. Instead, a separate property
contains the default-units aliases.

Point and value strings use a specific unit type and its associated
precision for parsing and formatting. Precision is the number of digits
displayed to the right of the decimal point. Additionally, other
parameters can affect the formatting and parsing of certain point and
value strings. For example, geographic coordinates use the geographic
order and hemisphere designation for formatting and parsing operations.
This functionality is used to support various units and formatting
needs, such as the specification of parameters for a projection
algorithm, or a coordinate readout in a particular reference space.
