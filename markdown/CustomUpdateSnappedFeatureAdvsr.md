# CustomUpdateSnappedFeatureAdvsr

The **CustomUpdateSnappedFeatureAdvsr** interface is the mechanism
through which an operation object of type UpdateSnappedFeature
communicates with a custom event handler object.

**Typelib:** PPCVsr   **ProgID:** PPCVsr.CustomUpdateSnappedeatureAdvsr

  ------------------------ ------------------------------- ---
  Properties:                                               
  ApplicationInformation   ApplicationInformation Object   r
  InputSnapResult          SnapResult Object               r
  SnappingRecordset        GRecordset Object               r
  ------------------------ ------------------------------- ---

 

+:----------------------------+:---------------------------------------+
| Events:                     |                                        |
+-----------------------------+----------------------------------------+
| AfterAddCoincidentVertex    | \[in\] Boolean Canceled,\              |
|                             | \[in\] Boolean CoincidentVertexAdded   |
+-----------------------------+----------------------------------------+
| AfterBreak                  | \[in\] Boolean Canceled,\              |
|                             | \[in\] Boolean FeatureBroken,\         |
|                             | \[in\] Variant NewFeature1Bookmark,\   |
|                             | \[in\] Object NewFeture1Geometry,\     |
|                             | \[in\] Variant NewFeature2Bookmark,\   |
|                             | \[in\] Object NewFeture2Geometry       |
+-----------------------------+----------------------------------------+
| AfterOperation              | \[in\] Boolean Canceled                |
+-----------------------------+----------------------------------------+
| BeforeAddCoincidentVertex   | \[out\] Boolean Cancel                 |
+-----------------------------+----------------------------------------+
| BeforeBreak                 | \[out\] Boolean Cancel                 |
+-----------------------------+----------------------------------------+
| BeforeOperation             | \[out\] Boolean Cancel                 |
+-----------------------------+----------------------------------------+
| OverrideAddCoincidentVertex | \[out\] Boolean Cancel,\               |
|                             | \[out\] Boolean Overridden,\           |
|                             | \[out\] Boolean CoincidentVertexAdded  |
+-----------------------------+----------------------------------------+
| OverrideBreak               | \[out\] Boolean Cancel,\               |
|                             | \[out\] Boolean Overridden,\           |
|                             | \[out\] Boolean FeatureBroken,\        |
|                             | \[out\] Variant NewFeature1Bookmark,\  |
|                             | \[out\] Object NewFeture1Geometry,\    |
|                             | \[out\] Variant NewFeature2Bookmark,\  |
|                             | \[out\] Object NewFeture2Geometry      |
+-----------------------------+----------------------------------------+
| OverrideOptions             | \[out\] UpdateSnappedFeatureOptions    |
|                             | UpdateSnappedFeatureOptions            |
+-----------------------------+----------------------------------------+

 
