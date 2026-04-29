# GeocodePipe Object

### Description

The **GeocodePipe** object provides a pipe interface for geocoding.
Geocoding is the act of converting descriptive information into
locations. Address geocoding is the act of doing so when the descriptive
information is in the form of an address.

Centerline geocoding is where the underlying geographic data consists
mainly of a street network or other linear data that is attributed with
left/right address ranges. The processing required in this case
basically requires finding the correct street segment, and then
interpolating the position based on the address range attributes.

Rooftop geocoding is where the underlying geographic data is represented
using features of any geometry type that have identifying attributes.
The processing required in this case is basically a parse and search for
a record whose attributes match the input.

The **GeocodePipe** takes as input a recordset that contains address
information and which produces a recordset that contains a geometry used
to represent the location of the address (possibly offset from the
centerline in the appropriate direction), as well as other output
information about the matching process, including a match score and
status.

All of the fields from the input recordset will appear in the output
recordset.
