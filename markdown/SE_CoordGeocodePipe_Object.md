# CoordGeocodePipe Object

### Description

The **CoordinateGeocodePipe** object produces spatial geometry data for
coordinate attribute values. The spatial data is in a designated
geometry field of the output recordset and is in the form of oriented
point geometries.

To implement the **CoordinateGeocodePipe** object, create and configure
a **CoordGeocodePipe** object. This object requires the following:

- An input recordset containing coordinate values.
- The name of the coordinate fields in the input recordset.
- The name of output fields added to the output recordset by the pipe.
- A **CoordSystem** object.

### Remarks
