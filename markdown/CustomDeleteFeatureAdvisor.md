# CustomDeleteFeatureAdvisor

The [CustomDeleteFeatureAdvisor]{style="font-weight: bold;"} object
provides the events that let you override or extend the behavior of the
DeleteFeature operation using a custom event handler.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomDeleteFeatureAdvisor

  ------------- ------------------- ---
  Properties:                        
  Recordset     GRecordset Object   r
  ------------- ------------------- ---

 

+--------------------+-------------------------------+
| Events:            |                               |
+--------------------+-------------------------------+
| AfterOperation     | \[in\] Boolean Canceled       |
+--------------------+-------------------------------+
| BeforeOperation    | \[out\] Boolean Cancel        |
+--------------------+-------------------------------+
| InvokeSubOperation | \[in\] String OperationType,\ |
|                    | \[in\] Object Advisor         |
+--------------------+-------------------------------+
