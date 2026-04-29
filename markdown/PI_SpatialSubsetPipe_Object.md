# SpatialSubsetPipe Object

### Description

To implement the Spatial Subset Pipe, create and configure a
**SpatialSubsetPipe** object. The **SpatialSubsetPipe** object takes as
input two recordsets and corresponding geometry field names, along with
an output field name, a spatial operator, an optional distance value,
and a \"not\" qualifier for the spatial operator. The input recordset
provides the features to be filtered. The filter recordset provides the
features by which to do the filtering. The coordinate system of the two
geometry fields must match. The operator provides the spatial condition
that will be evaluated to determine whether an input feature is to be
filtered. The result is a new recordset that contains zero or more rows
from the input recordset, and all fields from the input recordset plus
one additional field.

The output field is the status field. By default this field will be
null, but if a failure occurs in performing the spatial evaluation, then
this field will contain an error string describing the failure. If the
geometry in the input recordset was not intersected by geometries in the
filter recordset, then no record is produced in the output recordset.
All the input recordset fields will be passed through to the output
recordset.

### Remarks

The following dataservers implement a special memory cache in certain
instance to increase performance: ORM and OOM. This cache will increase
the perfomance of spatial pipes but require that certain conditions are
met. When using recordsets from one of these data sources with a spatial
pipe, the geometry cache must be in a certain state in order for the
spatial query to succeed. This condition can be met by performing one of
the following actions:

- Do not access the geometry of any of the input recordsets before
  assigning the OutputRecordset property of the pipe.

  \- OR -

- If the geometry is accessed, perform a move on the recordset to reset
  the cache.
