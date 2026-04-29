# GMTableStorage Object

### Description

The **GMTableStorage** object allows a feature class or query in a
GeoWorkspace to be output to a GDO table in any read/write connection
available in that same GeoWorkspace.

The control supports the following two modes:

- *Creating a new table* - Once the selected feature class or query is
  successfully output to a new table, the control then creates an
  originating pipe on the new table and appends the resulting recordset
  to the "Features" subfolder of the document's query folder.
- *Appending to an existing table* - If output to an existing table, the
  recordset for the table (if one exists) is located and returned.
  Confirmation must be given as to whether to append to the existing
  feature class. Getting the output recordset invokes the underlying
  **OutputTableService** and performs the detailed table-level and
  field-level checking provided by that service. If errors are
  encountered in writing to the feature class, they are passed through
  the control and onto the container to display to the user.\
  If no errors are encountered, the control appends the input recordset
  to the existing table and creates an originating pipe on the modified
  table. Then, the resulting recordset is added to the "Features"
  subfolder of the document's query folder (if it's not already there).
  This recordset is returned as the output recordset.

This control provides two comboboxes and a textbox for gathering the
output connection, the output feature class, and the optional
description, respectively. Only read/write connections are presented.
Basic validation rules on a keyed-in feature class name are that the
rules must start with a letter and they must can contain letters,
numbers, and/or underscores. More specific rules may apply on a
server-specific basis. If the user keys in a description, it is
associated with the output feature class metadata (through the
Description property of the **TableProperty** metadata object).

### Remarks

This storage control uses the **OutputTableService** and
**OriginatingPipe** to perform its processing.

This control sets properties on the **OutputTableService** as follows:

- OutputConnection is set to connection selected on control.
- OutputTableName is set to feature class selected on control.
- OutputMode is set to *gmopmNewOrAppend*.

This control then uses an **OriginatingPipe** to generate a new
recordset from the new or existing table. No projection is performed on
the columns of the input recordset. Thus, the entire recordset is
written to the specified feature class, and, subsequently, the
originating pipe pulls all columns in creating the output recordset.
