# InputSecondCoordFieldName Property

### Description

The **InputSecondCoordFieldName** property sets or gets the field name
in the input recordset containing the second coordinate value. The
meaning of \"SecondCoord\" is determined from the **UnitAndFormatSpec**
object associated with the input **CoordSystem** object:

**UnitAndFormatSpec**.[**GeogCoordOrd**](ms-its:GRHCSS.chm::/CS_GeogCoordOrd_Property.htm)
property (for a Geographic CS)

- If csgoLongitudeLatitude, then this field holds the Latitude value.
- If csgoLatitudeLongitude, then this field holds the Longitude value.

**UnitAndFormatSpec**.[**ProjQuadrantOpt**](ms-its:GRHCSS.chm::/CS_ProjQuadrantOpt_Property.htm)
property (for a Projected CS).

- If ***cspqXYPositiveEastNorth***, then this field holds the North
  value.
- If ***cspqXYPositiveEastSouth***, then this field holds the South
  value.
- If ***cspqXYPositiveWestNorth***, then this field holds the North
  value.
- If ***cspqXYPositiveWestSouth***, then this field holds the South
  value.
- If ***cspqXYPositiveNorthEast***, then this field holds the East
  value.
- If ***cspqXYPositiveNorthWest***, then this field holds the West
  value.
- If ***cspqXYPositiveSouthEast***, then this field holds the East
  value.
- If ***cspqXYPositiveSouthWest***, then this field holds the West
  value.

This input field can be of type ***gdbText***, ***gdbInteger***,
***gdbLong***, ***gdbSingle***, or ***gdbDouble***.

### Syntax

object.**InputSecondCoordFieldName**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-Write String

### Remarks

You must specify the **SecondFirstCoordFieldName** before referencing
the **OutputRecordset** property. Otherwise, an error results.
