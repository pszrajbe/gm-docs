# ExportCatalogRecordService Object

### Description

**ExportCatalogRecordService** exports a catalog record from a catalog
to the user-specified file format. The service identifies the catalog
record with the given title, and exports it as a file in the specified
location. The service also generates a log file for the exported record.

The table below explains the supported formats, the associated options,
and output file naming convention:

+-------------+-------------------------+-------------+----------------+-------------------------------+
| **Output    | **Format property       | **File      | **Exported     | **Valid options property      |
| format**    | value**                 | extension** | file naming    | constants**                   |
|             |                         |             | convention**   |                               |
+-------------+-------------------------+-------------+----------------+-------------------------------+
| GeoMedia    | gmccExportFormatGCE     | .GCE        | \<title\>.GCE  |                               |
| Catalog     |                         |             |                |                               |
| Exchange    |                         |             |                |                               |
+-------------+-------------------------+-------------+----------------+-------------------------------+
| FGDC        | gmccExportFormatTXT     | .TXT        | \<title\>.TXT  | gmccOptionsBiologicalProfile\ |
| Encoded     |                         |             |                | gmccOptionsRollUp             |
| ASCII       |                         |             |                |                               |
+-------------+-------------------------+-------------+----------------+-------------------------------+
| FGDC        | gmccExportFormatFGDCXML | .XML        | \<title\>.XML  | gmccOptionsBiologicalProfile  |
| Encoded XML |                         |             |                |                               |
+-------------+-------------------------+-------------+----------------+-------------------------------+
| HTML format | gmccExportFormatHTML    | .HTM        | \<title\>.HTML | gmccOptionsBiologicalProfile\ |
|             |                         |             |                | gmccOptionsRollUp\            |
|             |                         |             |                | gmccOptionsMap                |
+-------------+-------------------------+-------------+----------------+-------------------------------+
