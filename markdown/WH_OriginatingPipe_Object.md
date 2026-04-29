# OriginatingPipe Object

### Description

The **OriginatingPipe** object defines a database query criterion and
produces a recordset according to that criterion. Furthermore, the
**OriginatingPipe** object also is the source of some of the recordset
extension objects (such as the **ExtendedPropertySet** object). See the
**Extensions & Extended Properties** topic for more information.

Properties for the **OriginatingPipe** object provide the following
controls:

- Specify the database table from which to extract data.
- Specify an SQL-equivalent WHERE clause to limit the retrieved records.
- Specify a spatial criteria to set geometric extents and relationships
  (intersecting, contained within, and so forth) to limit the retrieved
  records.
- Generate an output recordset according to the query requirements.

### Remarks

The **Connection.CreateOriginatingPipe** method creates the
**OrigininatingPipe** object. Therefore, a database connection must be
made (**Connection.Connect** method executed) before the
**CreateOriginatingPipe** method is called.

The **OutputRecordset** property produces a recordset when it is
referenced. As a minimum, the database table must be specified before
the output recordset is referenced. If the recordset is to be generated
according to a WHERE-clause filter and/or a spatial filter, their
respective properties must be set before the output recordset is
referenced

.

The **Table** property specifies the name of the table to query. The
**Filter** property accepts a WHERE clause to restrict the records in
the specified table. A spatial filter restricts the recordset by
selecting records according to their relationship to a geometric object.
For example, the spatial filter could limit the recordset to rows with
geometries that intersect a **PolygonGeometry** object. The spatial
filter is specified through three properties as follows:

- The **SpatialOperator** property specifies the spatial relationship
  between a geometry object specified by the **SpatialFilter** property
  and the geometry specified by the GeometryFieldName property data. For
  example, the spatial operator may specify to retrieve only records
  with a geometry contained within a rectangle.
- The **SpatialFilter** property specifies the geometric object (fence)
  which is used in comparisons with the Geometries specified in the
  **GeometryFieldName** property. This object\'s geometry must be
  specified before referencing the output recordset.
- The **GeometryFieldName** property specifies the name of the
  recordset\'s field that contains the geometry data against which
  comparisons are made.

To add a feature class that is to be spatially filtered to the legend,
use the following steps:

- Before creating a recordset via an OriginatingPipe, check the
  \'Features\' QueryFolder for an existing entry for that feature class.
- If one exists, use the associated recordset, using Notification to
  re-open it since the application may have closed it. Otherwise use the
  OriginatingPipe to create a new one.
- Pass the recordset through a CSSTransformPipe.
- When adding to the Legend using the transformed recordset, check for
  an existing entry. If one exists, copy it as a new entry, setting any
  different properties such as style, visibilty, and so forth;
  otherwise, add a new entry.
- Add an entry in the \'Features\' QueryFolder using the untransformed
  recordset if one does not already exist.
