# VerticalDatumStr Property

### Description

The **VerticalDatumStr** property specifies the vertical datum
referenced by all of the reference spaces of the **CoordSystem** object
that contains the given **GeogSpace** object. The vertical datum is
specified using a string from a list of standard (predefined) vertical
datum character string names.

The list of standard (predefined) vertical datum character string names
may be obtained using the **DGMStringCollection** object returned from
the **GeogSpace.VerticalDatumStrings** property.

### Syntax

object.**VerticalDatumStr**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write String

### Remarks

If the vertical datum is set to *Unspecified* the vertical datum
reference is not specified. If the vertical datum is set to *Ellipsoid
(geometric)* the vertical datum reference is the ellipsoid defined by
the horizontal geodetic datum setting and vertical references are thus
geometric. All other vertical datum settings denote an orthometric
vertical reference (refering to an equipotential gravitational surface).
