# SpatialIntersectionPipe Object

### Description

The **SpatialIntersectionPipe** object will take as input two recordsets
and the corresponding geometry field names, along with two output field
names and a spatial operator. The two recordsets provide the geometries
to be intersected. The coordinate systems of the two geometry fields
must match. The operator provides the spatial condition that will be
evaluated to determine whether the geometries intersect. The result is a
new recordset which contains zero or more rows, fields from both input
recordsets, and two additional fields.

The first additional field is the output geometry field, which contains
the intersecting portion of any two geometries that intersect. The pipe
uses the topology engine to determine the spatial intersection. If
geometries from the two recordsets do not meet, then no record is
produced in the output recordset. If they meet at multiple,
discontiguous locations, then one record is produced with a geometry
collection containing each such location. The second output field is the
status field. By default this field will be null, but if a failure
occurs in determining the output intersection geometry, then this field
will contain an error string describing the failure.

### Remarks
