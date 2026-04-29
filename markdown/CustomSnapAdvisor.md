# CustomSnapAdvisor

The **CustomSnapAdvisor** interface is the mechanism through which an
operation object of type Snap communicates with a custom event handler
object.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomSnapAdvisor

  ------------------------ ------------------------------- ---
  Properties:                                               
  AnchorPoint              Point Object                    r
  ApplicationInformation   ApplicationInformation Object   r
  InputObjects             Object                          r
  InputPoint               Point Object                    r
  IntersectingObject       Object                          r
  ParallelGeometry         Object                          r
  SnappingGeometry         Object                          r
  SnappingRecordset        GRecordset Object               r
  ------------------------ ------------------------------- ---

 

+:----------------------------+:---------------------------------------+
| Events:                     |                                        |
+-----------------------------+----------------------------------------+
| AfterCheckBestSnapResult    | \[in\] Boolean Canceled,\              |
|                             | \[out\] SnapResult                     |
|                             | BestSnapOperationResult                |
+-----------------------------+----------------------------------------+
| AfterOperation              | \[in\] Boolean Canceled,\              |
|                             | \[out\] SnapResult SnapOperationResult |
+-----------------------------+----------------------------------------+
| AfterSnapToGeometry         | \[in\] Boolean Canceled,\              |
|                             | \[out\] SnapResult SnapOperationResult |
+-----------------------------+----------------------------------------+
| BeforeCheckBestSnapResult   | \[in\] SnapResult                      |
|                             | BestSnapOperationResult,\              |
|                             | \[out\] Boolean Cancel                 |
+-----------------------------+----------------------------------------+
| BeforeOperation             | \[out\] Boolean Cancel                 |
+-----------------------------+----------------------------------------+
| BeforeSnapToGeometry        | \[in\] Object SnapItem,\               |
|                             | \[out\] Boolean Cancel                 |
+-----------------------------+----------------------------------------+
| OverrideCheckBestSnapResult | \[in\] SnapResult SnapOperationResult\ |
|                             | \[out\] Boolean Cancel,\               |
|                             | \[out\] Boolean Overridden,\           |
|                             | \[out\] SnapResult                     |
|                             | BestSnapOperationResult                |
+-----------------------------+----------------------------------------+
| OverrideOperation           | \[out\] Boolean Cancel,\               |
|                             | \[out\] Boolean Overridden,\           |
|                             | \[out\] SnapResult SnapOperationResult |
+-----------------------------+----------------------------------------+
| OverrideOptions             | \[out\] SnapOptions SnapOptions        |
+-----------------------------+----------------------------------------+
| OverrideSnapToGeometry      | \[in\] Object SnapItem,\               |
|                             | \[out\] Boolean Cancel,\               |
|                             | \[out\] Boolean Overridden,\           |
|                             | \[out\] SnapResult SnapOperationResult |
+-----------------------------+----------------------------------------+

 
