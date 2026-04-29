# CatalogConnection / CatalogConnections

The **CatalogConnection** object performs connection operations related
to the FGDC metadata.

**Typelib:** GMCatalogObjects   **ProgID:**
GMCatalogObjects.CatalogConnection

+-------------------------------------+----------------------+-----+
| Properties:                         |                      |     |
+-------------------------------------+----------------------+-----+
| ConnectionString                    | BSTR                 | r/w |
+-------------------------------------+----------------------+-----+
| ConnectionType                      | CatalogType Enum     | r   |
+-------------------------------------+----------------------+-----+
| Mode                                | CatalogMode Enum     | r/w |
+-------------------------------------+----------------------+-----+
| Name                                | BSTR                 | r/w |
+-------------------------------------+----------------------+-----+
| Status                              | CatalogStatus Enum   | r   |
+-------------------------------------+----------------------+-----+

 

+-----------------------------+---+
| Methods:                    |   |
+-----------------------------+---+
| Connect                     |   |
+-----------------------------+---+
| Disconnect                  |   |
+-----------------------------+---+

The **CatalogConnections** object is a collection of
**CatalogConnection** objects.

**Typelib:** GMCatalogObjects   **ProgID:**
GMCatalogObjects.CatalogConnections

  ------------- ------ ---
  Properties:           
  Count         Long   r
  ------------- ------ ---

 

+----------+---------------------------------------------------+
| Methods: |                                                   |
+----------+---------------------------------------------------+
| Append   | \[in\] ICatalogConnection\* pCatalogConnection    |
+----------+---------------------------------------------------+
| Item     | \[in\] Variant varIndex\                          |
|          | \[out,retval\] ICatalogConnection\*\* ReturnValue |
+----------+---------------------------------------------------+
| Remove   | \[in\] Variant varIndex                           |
+----------+---------------------------------------------------+
