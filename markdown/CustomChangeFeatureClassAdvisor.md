# CustomChangeFeatureClassAdvisor

The **CustomChangeFeatureClassAdvisor** object is created by the
ChangeFeatureClass operation and is used by it to communicate with an
EventHandler.

**Typelib:** PPCVsr   **ProgID:**
GeoMedia.CustomChangeFeatureClassAdvisor

  ------------------------- ------------------- ---
  Properties:                                    
  CopyMatchingAttributes    Boolean             r
  DeleteOriginalFeature     Boolean             r
  InputGeometryFieldName    String              r
  InputRecordset            GRecordset Object   r
  OutputGeometryFieldName   String              r
  OutputRecordset           GRecordset Object   r
  ------------------------- ------------------- ---

 

+--------------------+------------------------------------+
| Events:            |                                    |
+--------------------+------------------------------------+
| AfterOperation     | \[in\] Boolean Canceled            |
+--------------------+------------------------------------+
| AfterWriteResult   | \[in\] Boolean  Canceled,\         |
|                    | \[in\] Boolean FeatureClassChanged |
+--------------------+------------------------------------+
| BeforeOperation    | \[out\] Boolean Cancel             |
+--------------------+------------------------------------+
| BeforeWriteResult  | \[out\] Boolean Cancel             |
+--------------------+------------------------------------+
| InvokeSubOperation | \[in\] String OperationType,\      |
|                    | \[in\] Object Advisor              |
+--------------------+------------------------------------+
