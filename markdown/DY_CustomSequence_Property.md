# CustomSequence Property

### Description

The **CustomSequence** property specifies a linear dash-gap sequence
along the line to be used in rendering linear geometry. The Behavior
Type is Constant or Dynamic, the Node Location is Leaf node, the
Animation is Standard, and the default value is an empty string.

### DataType

String

### Remarks

The format of the string is *dash;gap;dash;gap;*, and so forth. If the
**SequenceUnitMode** is set to *gmgroSequenceUnitModeFixedToUnitType*,
the dash and gap values are in paper or device units, depending on the
value of the **UnitType** property. If the **SequenceUnitMode** is set
to *gmgroSequenceUnitModeProportionalToWidth*, the dash and gap values
are in width units. Note that if a dash is provided, the gap must also
be provided. If the sequence is an empty string and the sequence type is
*gmgroSequenceTypeCustom*, a solid line is drawn.

The dash length takes into account the dash caps, so that the overall
size including the dash caps is equal to the dash length where possible.
If the dash length is less than or equal to the width of the line, the
dash becomes a dot. A dot for a flat dash cap is a square, a dot for a
round dash cap is a circle, and a dot for a triangle dash cap is a
diamond.

The **CustomSequence** is formatted in English form, the decimal point
is a dot \'.\', and the separator is a semicolon \';\'.

For 3D styles, this property is not supported and will be ignored.
