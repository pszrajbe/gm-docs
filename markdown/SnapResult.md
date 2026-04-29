# SnapResult

The **SnapResult** object provides a standard vehicle for passing
information obtained from the call to **AdvancedSnapService** used in
the Snap Operation to other operations and custom objects.

**Typelib:** PPSupt   **ProgID:** PPSupt.SnapResult

  -------------------- ----------------- -----
  Properties:                             
  KeyPointIndex        Long              r/w
  KeyPointTotalIndex   Long              r/w
  ParallelLine         Object            r/w
  ParentGeometry       Geometry Object   r/w
  SnapDistance         Double            r/w
  SnapGeometry         Geometry Object   r/w
  SnapObject           Object            r/w
  SnapPoint            Point Object      r/w
  SnapType             Long              r/w
  -------------------- ----------------- -----

 

  ---------- ------------------------------------
  Methods:    
  Load       \[in\] SnapResult SourceSnapResult
  ---------- ------------------------------------

 
