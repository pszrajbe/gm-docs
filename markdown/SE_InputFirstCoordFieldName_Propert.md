# InputFirstCoordFieldName Property

### Description

The **InputFirstCoordFieldName** property sets or gets the field name in
the input recordset containing the first coordinate value. The meaning
of \"FirstCoord\" is determined from the **UnitAndFormatSpec** object
associated with the input **CoordSystem** object:

**UnitAndFormatSpec**.[**GeogCoordOrd**](ms-its:GRHCSS.chm::/CS_GeogCoordOrd_Property.htm)
property (for a Geographic CS)

- If csgoLongitudeLatitude, then this field holds the Longitude value.
- If csgoLatitudeLongitude, then this field holds the Latitude value.

**UnitAndFormatSpec**.[**ProjQuadrantOpt**](ms-its:GRHCSS.chm::/CS_ProjQuadrantOpt_Property.htm)
property (for a Projected CS).

- If ***cspqXYPositiveEastNorth***, then this field holds the East
  value.
- If ***cspqXYPositiveEastSouth***, then this field holds the East
  value.
- If ***cspqXYPositiveWestNorth***, then this field holds the West
  value.
- If ***cspqXYPositiveWestSouth***, then this field holds the West
  value.
- If ***cspqXYPositiveNorthEast***, then this field holds the North
  value.
- If ***cspqXYPositiveNorthWest***, then this field holds the North
  value.
- If ***cspqXYPositiveSouthEast***, then this field holds the South
  value.
- If ***cspqXYPositiveSouthWest***, then this field holds the South
  value.

This input field can be of type ***gdbText***, ***gdbInteger***,
***gdbLong***, ***gdbSingle***, or ***gdbDouble***.

### Syntax

object.**InputFirstCoordFieldName**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-Write String

### Remarks

You must specify the **InputFirstCoordFieldName** before referencing the
**OutputRecordset** property. Otherwise, an error results.
