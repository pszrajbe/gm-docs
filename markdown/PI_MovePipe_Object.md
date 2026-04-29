# MovePipe Object

### Description

The **MovePipe** object moves geometries contained in an input recordset
and places the moved geometries in an output recordset. The geometries
can be moved in the X, Y, and/or Z directions.

Properties for the **MovePipe** object provide the following controls:

- Specify the input recordset containing the geometries to be moved.
- Specify the field containing the specific geometries within the
  recordset.
- Specify the field in the output recordset to contain the moved
  geometries.
- Generate an output recordset containing all original fields along with
  the newly moved geometries.
- Set the offsets for movement in the X, Y, and Z directions.

### Remarks

The **MovePipe** object retains all original fields in the input
recordset. When it creates an output recordset, the field designated by
the **OutputGeometryFieldName** property is appended. This field
contains the moved geometries.
