# LibraryConnection / LibraryConnections

A **LibraryConnection** is a local (that is, within a workspace)
reference to a *library* of objects stored outside the workspace.

**Typelib:** PLSS   **ProgID:**  GeoMedia.LibraryConnection

+-------------------------------------+----------------------+-----+
| Properties:                         |                      |     |
+-------------------------------------+----------------------+-----+
| ConnectionString                    | String               | r/w |
+-------------------------------------+----------------------+-----+
| Description                         | String               | r/w |
+-------------------------------------+----------------------+-----+
| Library                             | Object               | r/w |
+-------------------------------------+----------------------+-----+
| Mode                                | Long                 | r/w |
+-------------------------------------+----------------------+-----+
| Name                                | String               | r/w |
+-------------------------------------+----------------------+-----+
| Status                              | Integer              | r   |
+-------------------------------------+----------------------+-----+

 

+------------------------+-----------------------------+
| Methods:               |                             |
+------------------------+-----------------------------+
| Connect                | \[in\]                      |
|                        | VARIANT_BOOLcreation_flag,\ |
|                        | \[in\] CoordSystemsMgr\*    |
|                        | objCSSMgr                   |
+------------------------+-----------------------------+
| Disconnect             | \[in\] VARIANT_BOOL         |
|                        | deletion_flag               |
+------------------------+-----------------------------+
| ReloadLibrary          |                             |
+------------------------+-----------------------------+

 

+----------------------+-----------------------------------------------+
| Events:              |                                               |
+----------------------+-----------------------------------------------+
| AfterConnect         | \[in\] VARIANT_BOOL canceled                  |
+----------------------+-----------------------------------------------+
| AfterDisconnect      | \[in\] VARIANT_BOOL canceled                  |
+----------------------+-----------------------------------------------+
| BeforeConnect        | \[out\] VARIANT_BOOL cancel                   |
+----------------------+-----------------------------------------------+
| BeforeDisconnect     | \[out\] VARIANT_BOOL cancel                   |
+----------------------+-----------------------------------------------+
| VersionUpgrade       | \[in/out\] gmlcSchemaUpgradeConstants         |
|                      | UpgradeMode                                   |
+----------------------+-----------------------------------------------+

 

The **LibraryConnections** object is a collection of
**LibraryConnection** objects.

**Typelib:** PLSS   **ProgID:** GeoMedia.LibraryConnections

  ------------- ------ ---
  Properties:           
  Count         Long   r
  ------------- ------ ---

 

+----------+-----------------------------------------------------+
| Methods: |                                                     |
+----------+-----------------------------------------------------+
| Append   | \[in\] LibraryConnection\* LibConnObject            |
+----------+-----------------------------------------------------+
| Item     | \[in\] Variant Index\                               |
|          | \[out,retval\] LibraryConnection Object ReturnValue |
+----------+-----------------------------------------------------+
| Remove   | \[in\] Variant vIndex\                              |
|          | \[out,retval\] LibraryConnection Object ReturnValue |
+----------+-----------------------------------------------------+

 

+--------------------+-------------------------------------------------+
| Events:            |                                                 |
+--------------------+-------------------------------------------------+
| AfterAppend        | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[in\] VARIANT_BOOL canceled                    |
+--------------------+-------------------------------------------------+
| AfterConnect       | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[in\] VARIANT_BOOL canceled                    |
+--------------------+-------------------------------------------------+
| AfterDisconnect    | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[in\] VARIANT_BOOL canceled                    |
+--------------------+-------------------------------------------------+
| AfterRemove        | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[in\] VARIANT_BOOL canceled                    |
+--------------------+-------------------------------------------------+
| BeforeAppend       | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[out\] VARIANT_BOOL canceled                   |
+--------------------+-------------------------------------------------+
| BeforeConnect      | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[out\] VARIANT_BOOL canceled                   |
+--------------------+-------------------------------------------------+
| BeforeDisconnect   | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[out\] VARIANT_BOOL canceled                   |
+--------------------+-------------------------------------------------+
| BeforeRemove       | \[in\] LibraryConnection\* pLibConnection,      |
|                    | \[out\] VARIANT_BOOL canceled                   |
+--------------------+-------------------------------------------------+

 
