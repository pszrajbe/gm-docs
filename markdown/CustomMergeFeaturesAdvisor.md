# CustomMergeFeaturesAdvisor

The **CustomMergeFeaturesAdvisor** object is created by the
MergeFeatures operation and used by it to communicate with a custom
event handler.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomMergeFeaturesAdvisor

  ------------------------ ------------------------------- ---
  Properties:                                               
  ApplicationInformation   ApplicationInformation Object   r
  Bookmarks                GMCollection Object             r
  Recordsets               GMCollection Object             r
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
