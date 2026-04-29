# VerticalDatumVal Property

### Description

The **VerticalDatumVal** property specifies the vertical datum
referenced by all of the reference spaces of the **CoordSystem** object
that contains the given **GeogSpace** object. The vertical datum is
specified using a constant value from an enumeration. Select the
**Constant** button for a list of acceptable constants.

### Syntax

object.**VerticalDatumVal**

### Elements

**object**

Required. The **GeogSpace** object.

### DataType

Read-write Constant

### Remarks

If the vertical datum is set to *csvdUnspecified* the vertical datum
reference is not specified. If the vertical datum is set to
*csvdEllipsoid* the vertical datum reference is the ellipsoid defined by
the horizontal geodetic datum setting and vertical references are thus
geometric. All other vertical datum settings denote an orthometric
vertical reference (refering to an equipotential gravitational surface).
