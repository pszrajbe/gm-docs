# SQLPipelineConstructionService

The **SQLPipelineConstructionService** object is a COM component to
support partial implementation of the optional **OpenRecordset** method
in data servers that were developed using the GDO Server Kit. One reason
to implement **OpenRecordset** is to provide access to native spatial
filtering, but the GDOFramework currently requires that
**Openrecordset** process the entire query.
**SQLPipelineConstructionService** assists data servers in fine
filtering a coarse-filtered recordset, attribute filtering, and so
forth.

**Typelib:**   **ProgID:** GeoMedia.SQLPipelineConstructionService

+----------------------------------------------+-----------------------+-----+
| **Properties:**                              |                       |     |
+----------------------------------------------+-----------------------+-----+
| FromClauseCallback                           | IGMFromClauseCallback | r/w |
+----------------------------------------------+-----------------------+-----+

 

+--------------------------------+------------------------+
| **Methods:**                   |                        |
+--------------------------------+------------------------+
| ProcessFromClause              | \[in\] BSTR            |
|                                | SQLString,\            |
|                                | \[in\] Variant type,\  |
|                                | \[in\] Variant         |
|                                | options\               |
|                                | \[ret\] GRecordset     |
|                                | FAR\* FAR\* Return     |
+--------------------------------+------------------------+
| ProcessOrderByClause           | \[in\] BSTR            |
|                                | SQLString,\            |
|                                | \[in\] GRecordset      |
|                                | FAR\* pSource\         |
|                                | \[ret\] GRecordset     |
|                                | FAR\* FAR\* Return     |
+--------------------------------+------------------------+
| ProcessSelectClause            | \[in\] BSTR            |
|                                | SQLString,\            |
|                                | \[in\] GRecordset      |
|                                | FAR\* pSource\         |
|                                | \[ret\] GRecordset     |
|                                | FAR\* FAR\* Return     |
+--------------------------------+------------------------+
| ProcessSpatialFilter           | \[in\] Variant         |
|                                | SpatialOp,\            |
|                                | \[in\] Variant         |
|                                | SpatialGeometryFilter\ |
|                                | \[in\] Variant         |
|                                | GeometryFieldName\     |
|                                | \[in\] GRecordset      |
|                                | FAR\* pSource\         |
|                                | \[ret\] GRecordset     |
|                                | FAR\* FAR\* Return     |
+--------------------------------+------------------------+
| ProcessWhereClause             | \[in\] BSTR            |
|                                | SQLString,\            |
|                                | \[in\] GRecordset      |
|                                | FAR\* pSource\         |
|                                | \[ret\] GRecordset     |
|                                | FAR\* FAR\* Return     |
+--------------------------------+------------------------+

 
