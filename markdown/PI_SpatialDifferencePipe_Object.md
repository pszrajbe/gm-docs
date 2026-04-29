# SpatialDifferencePipe Object

### Description

The **SpatialDifferencePipe** object accepts input two recordsets, two
geometry field names, and two output field names. The input recordset
provides the geometries to mask. The mask recordset provides the
geometries to use as a mask.

The result is a new recordset that contains a row from the input
recordset with two additional fields. The first field is the output
geometry field. This field contains the portion of the geometry that was
not overlaid by the geometry in the mask recordset. If geometries in the
mask recordset completely overlay the geometry in the input recordset,
then the pipe does not produce a record in the output recordset.

The second output field is the status field. This field is empty by
default. If a failure occurs determining the output geometry, then this
field contains an error string describing the failure. All input
recordset fields pass to the output recordset.

### Remarks

With GeoMedia 3.0, this pipe only supports area-to-area masking of
features.

With GeoMedia 5.0, support for fields of type gdbLinear and gdbPoint has
been added. Not all combinations of input geometry types are allowed --
the mask geometry field must be of equal or higher order than the input
geometry field (areas are higher than lines and lines are higher than
points). Specifically, the following combinations are not allowed and
will cause an error to be thrown:

- Area - Line
- Area - Point
- Line - Point
