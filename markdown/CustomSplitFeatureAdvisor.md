# CustomSplitFeatureAdvisor

The **CustomSplitFeatureAdvisor** object is created by the SplitFeature
operation and used by it to communicate with a custom event handler.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomSplitFeatureAdvisor

  ------------------------ ------------------------------- ---
  Properties:                                               
  ApplicationInformation   ApplicationInformation Object   r
  Recordset                GRecordset Object               r
  SplitObject              Object                          r
  ------------------------ ------------------------------- ---

 

+--------------------+-------------------------------+
| Events:            |                               |
+--------------------+-------------------------------+
| AfterOperation     | \[in\] Boolean Canceled       |
+--------------------+-------------------------------+
| AfterWriteResult   | \[in\] Boolean  Canceled      |
+--------------------+-------------------------------+
| BeforeOperation    | \[out\] Boolean Cancel        |
+--------------------+-------------------------------+
| BeforeWriteResult  | \[out\] Boolean Cancel        |
+--------------------+-------------------------------+
| InvokeSubOperation | \[in\] String OperationType,\ |
|                    | \[in\] Object Advisor         |
+--------------------+-------------------------------+

 
