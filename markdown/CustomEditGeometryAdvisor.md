# CustomEditGeometryAdvisor

The **CustomEditGeometryAdvisor** object is created by the EditGeometry
operation and used by it to communicate with a custom event handler.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomEditGeometryAdvisor

  ------------------- --------------------------- -----
  Properties:                                      
  AnchorPoint         Point Object                r/w
  Angle               Double                      r/w
  AngleMode           AngleModeConstants          r
  EditType            EditGeometryTypeConstants   r
  GeometryFieldName   GeometryFieldName Object    r
  Height              Double                      r
  Indices             GMCollection Object         r
  NewPoints           GMCollection Object         r
  Offsets             GMCollection Object         r
  Recordset           GRecordset Object           r
  ------------------- --------------------------- -----

 

+--------------------+----------------------------------------+
| Events:            |                                        |
+--------------------+----------------------------------------+
| AfterOperation     | \[in\] Boolean Canceled                |
+--------------------+----------------------------------------+
| AfterWriteResult   | \[in\] Boolean  Canceled,\             |
|                    | \[in\] Object NewGeometry,\            |
|                    | \[in\] Boolean PropertiesOverridden,\  |
|                    | \[in\] Point AnchorPoint,\             |
|                    | \[in\] Double Angle,\                  |
|                    | \[in\] Boolean AppendSegement,\        |
|                    | \[in\] Double Height,\                 |
|                    | \[in\] GMCollection NewPoints,\        |
|                    | \[in\] GMCollection Offsets            |
+--------------------+----------------------------------------+
| BeforeOperation    | \[out\] Boolean Cancel                 |
+--------------------+----------------------------------------+
| BeforeWriteResult  | \[in\] Object OriginalGeometry,\       |
|                    | \[in\] Object NewGeometry,\            |
|                    | \[out\] Boolean PropertiesOverridden,\ |
|                    | \[out\] Point AnchorPoint,\            |
|                    | \[out\] Double Angle,\                 |
|                    | \[out\] Boolean AppendSegment,\        |
|                    | \[out\] Double Height,\                |
|                    | \[out\] GMCollection NewPoints,\       |
|                    | \[out\] GMCollection Offsets,\         |
|                    | \[out\] Boolean Cancel                 |
+--------------------+----------------------------------------+
| InvokeSubOperation | \[in\] String OperationType,\          |
|                    | \[in\] Object Advisor                  |
+--------------------+----------------------------------------+
