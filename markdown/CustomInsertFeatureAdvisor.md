# CustomInsertFeatureAdvisor

The **CustomInsertFeatureAdvisor** interface is the mechanism through
which an operation object of type InsertFeature communicates with a
custom event handler object.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomInsertFeatureAdvisor

  ------------------------ ------------------------------- ---
  Properties:                                               
  ApplicationInformation   ApplicationInformation Object   r
  Recordset                GRecordset Object               r
  Recordset                GRecordset Object               r
  ------------------------ ------------------------------- ---

 

+:-----------------------+:-----------------------------------+
| Events:                |                                    |
+------------------------+------------------------------------+
| AfterAddGeometry       | \[in\] Boolean Canceled,\          |
|                        | \[in\] Boolean GeometryAdded,\     |
|                        | \[in\] Object AddedGeometry,\      |
|                        | \[in\] Object CurrentGeometry,\    |
|                        | \[in\] GMCollection SnapResults,\  |
|                        | \[out\] Boolean EndFeature         |
+------------------------+------------------------------------+
| AfterDeleteLastVertex  | \[in\] Boolean Canceled,\          |
|                        | \[in\] Boolean LastVertexDeleted,\ |
|                        | \[in\] Object CurrentGeometry      |
+------------------------+------------------------------------+
| AfterFeature           | \[in\] Boolean Canceled,\          |
|                        | \[in\] Boolean FeatureInserted,\   |
|                        | \[in\] Variant Bookmark,\          |
|                        | \[in\] Object Geometry             |
+------------------------+------------------------------------+
| BeforeAddGeometry      | \[in\] Object InputObject,\        |
|                        | \[in\] Object CurrentGeometry,\    |
|                        | \[in\] GMCollection SnapResults,\  |
|                        | \[out\] Boolean Cancel             |
+------------------------+------------------------------------+
| BeforeDeleteLastVertex | \[in\] Object CurrentGeometry,\    |
|                        | \[out\] Boolean Cancel             |
+------------------------+------------------------------------+
| BeforeFeature          | \[out\] Boolean Cancel             |
+------------------------+------------------------------------+
| AfterOperation         | \[in\] Boolean Canceled            |
+------------------------+------------------------------------+
| AfterWriteResult       | \[in\] Boolean  Canceled           |
+------------------------+------------------------------------+
| BeforeOperation        | \[out\] Boolean Cancel             |
+------------------------+------------------------------------+
| BeforeWriteResult      | \[out\] Boolean Cancel             |
+------------------------+------------------------------------+
| InvokeSubOperation     | \[in\] String OperationType,\      |
|                        | \[in\] Object Advisor              |
+------------------------+------------------------------------+

 
