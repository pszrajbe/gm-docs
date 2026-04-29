# ExportToGMLService Object

### Description

The **ExportToGMLService** object allows the user to export geometry and
attribute data from one or more input recordsets to GML 2.x and GML 3.x
format. The recordset data is written to a GML stream. The service
allows the user to write GML to a file, an ASP Response object, or any
other custom object that supports persistence. The
**ExportToGMLService** object also outputs the schema for the exported
GML file. The schema file provides a way to define the structure of the
GML file.

### Remarks

The **ExportToGMLService** object currently has the following
limitations:

- The service does not support the Append operation.
- The user cannot customize the coord separator, decimal separator, and
  coord pairs separator. The Service always outputs GML using the
  default separators.
- Feature instance attributes are not supported.
