# LibraryStorageService

The **LibraryStorageService** (or LSS) copies a GeoWorkspace object from
that source object space to a target library object space.

**Typelib:** PLSS   **ProgID:**  GeoMedia.LibraryStorageService

+-------------------------------------+----------------------+-----+
| Properties:                         |                      |     |
+-------------------------------------+----------------------+-----+
| CopyMode                            | Long                 | r/w |
+-------------------------------------+----------------------+-----+
| LibraryConnection                   | LibraryConnection    | r/w |
|                                     | Object               |     |
+-------------------------------------+----------------------+-----+
| TargetConnections                   | Connections Object   | r/w |
+-------------------------------------+----------------------+-----+
| TargetCoordSystemsMgr               | CoordSystemsMgr      | r/w |
|                                     | Object               |     |
+-------------------------------------+----------------------+-----+
| TargetQueryFolder                   | QueryFolder Object   | r/w |
+-------------------------------------+----------------------+-----+

 

+:----------------------------------+:----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| CopyFromLibrary                   | \[in\] BSTR bstrMoniker,\         |
|                                   | \[in\] VARIANT_BOOL               |
|                                   | battachMoniker\                   |
|                                   | \[out,retval\] IDispatch          |
|                                   | ReturnValue                       |
+-----------------------------------+-----------------------------------+
| CopyToLibrary                     | \[in\] IDispatch\* pObj,\         |
|                                   | \[in\] BSTR bstrParentMoniker\    |
|                                   | \[out,retval\] BSTR               |
|                                   | RemoteReferenceMoniker            |
+-----------------------------------+-----------------------------------+
| Delete                            | \[in\] BSTR bstrMoniker           |
+-----------------------------------+-----------------------------------+

 

  ---------------- ----------------------------------
  Events:           
  VersionUpgrade   \[in/out\] VARIANT_BOOL vbCancel
  ---------------- ----------------------------------

 
