###### Symbology Tab (Export To MicroStation 8 Parameters) {#t342921 .heading6}

This tab consists of the color, fill color, level, style, weight, and
graphic group of the DGN parameters.

### Tab Options {#tab-options .heading3}

**Color**

Specify the value of the design file color index number to be used when
writing elements to the design file.  Select the drop-down list to
select from the list of available numeric fields from the corresponding
feature class.  You can either specify a number (between 0 and 255) or a
field name.  If a field name has been specified for a particular feature
class being exported, the value of this field is used to set the
element\'s color.  The default value is 0.

**Fill color**

Specify the values of the design file fill color index number to be used
when writing closed elements to the design file.  A list of available
numeric fields from the corresponding feature class is given in the
drop-down list.  You can specify either a number (between 0 and 255) or
the field name to fill the closed elements.  If you do not specify a
value, the elements are exported without any fill information.  If a
field name has been specified for a particular feature class being
exported, the value of this field is used to set the element\'s color.
 This text box is only enabled for area features, and it is empty by
default.

**Level**

Specify the value used to define the design file level.  While exporting
to MicroStation V8 format, this value can be either text or integer.
 The integer value must be between 0 and 2147483647, which is considered
as the level number, and the next value must not exceed 512 characters,
which is considered as the level name.  The default value is 1.

**Style**

Specify the line style value of the design file. A list of the available
numeric fields from the corresponding feature class is listed in the
drop-down list.  You can specify a number (between 0 and 7) or specify
the field name.  If a field name has been specified, the value of this
field is used to set the style for each feature being exported.  This
property is used for the following geometry types: line, polyline,
polygon, rectangle, and boundary.  A value of zero is always used for
point and text geometry.  The default value is 0.

**Weight**

Specify the value of the line weight used in the design file.  Select
the drop-down list to select from a list of available numeric fields
from the corresponding feature class.  You can either specify a number
(between 0 and 31) or the field name.  If a field name has been
specified, the value of this field is used to set the weight for each
feature being exported.  The default value is 0.

**Graphic group**

Specify the graphic group number of the output design file elements. The
graphic group number is a permanent grouping of features for processing
as a single unit (similar to a select set, except that it is permanent
and you can have more than one). It is important to note that if this
value is set, the specified graphic group number is assigned to all
exported geometries. If this value is not set, the software will
automatically assign unique graphic group numbers to exported compound
geometries to allow them to retain their association in the output
design file.  The value of this field must be between 0 and 65535.  The
default value is 0.
