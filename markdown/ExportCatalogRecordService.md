# ExportCatalogRecordService

**ExportCatalogRecordService** exports a catalog record from a catalog
to the user-specified file format.

**Typelib:** GMCatalogRecordService   **ProgID:** n/a

+-------------------------------------+-------------------------+-----+
| Properties:                         |                         |     |
+-------------------------------------+-------------------------+-----+
| CatalogConnection                   | CatalogConnection       | r/w |
|                                     | Object                  |     |
+-------------------------------------+-------------------------+-----+
| Format                              | enumCatalogImportFormat | r/w |
|                                     | Enum                    |     |
+-------------------------------------+-------------------------+-----+
| Options                             | Short (Bitmask)         | r/w |
+-------------------------------------+-------------------------+-----+
| OutputFileLocation                  | String                  | r/w |
+-------------------------------------+-------------------------+-----+
| Sections                            | Bitmask (Integer)       | r/w |
+-------------------------------------+-------------------------+-----+
| Title                               | String                  | r/w |
+-------------------------------------+-------------------------+-----+

 

+-----------------------------+---+
| Methods:                    |   |
+-----------------------------+---+
| Execute                     |   |
+-----------------------------+---+
