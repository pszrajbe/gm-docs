# Query / Queries

**Query** object stores the name, description, and a pointer to a
recordset.

**Typelib:** PDBPipe  **ProgID:** GeoMedia.Query

  ----------------- --------------------- -----
  **Properties:**                          
  Description       String                r/w
  Name              String                r/w
  Recordset         Object                r
  PropertySet       GMProperties Object   r
  ----------------- --------------------- -----

[Queries ]{style="font-weight: bold;"}object contains a collection of
Query objects.

+-----------------------------------+-----------------------+---------+
| **Properties:**                   |                       |         |
+-----------------------------------+-----------------------+---------+
| Count                             | Long                  | r       |
+-----------------------------------+-----------------------+---------+
| Item                              | Variant               | r       |
+-----------------------------------+-----------------------+---------+

 

+----------------------+-----------------------------------------------+
| **Methods:**         |                                               |
+----------------------+-----------------------------------------------+
| Append               | \[in\] Object pQueryFolder                    |
+----------------------+-----------------------------------------------+
| Remove               | \[in\] Variant index                          |
+----------------------+-----------------------------------------------+
