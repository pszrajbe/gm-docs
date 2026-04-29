# GMQueryStorage Object

### Description

The **GMQueryStorage** object appends a query associated with an input
recordset to a query folder through a reusable custom control. This
control consists of two textboxes for the query name and description.
The name is required, while the description is optional.

Properties for the **GMQueryStorage** object provide the following
controls:

- Specify the input recordset for which the query name and description
  properties are to be set.
- Specify the **QueryFolder** object to which the query is to be
  appended.
- Generate an output recordset containing the modified query properties.

This control also fires a **Change** event to notify containers of
changes to the output recordset.

### Remarks

Specific behavior of this control is as follows:

- *Input recordset has a **Query** object not yet in the "Queries"
  subfolder* - The default name query name and optional description is
  assigned by the control. The control checks the name for uniqueness
  and displays an error until a unique name is entered. The control then
  appends the query to the "Queries" subfolder of the document's
  **QueryFolder**.
- *Input recordset has a **Query** object already in the "Queries"
  subfolder* - This situation allows the user to override the default
  name assigned by control and to add/modify an optional description.
  The control checks the name for uniqueness and displays an error until
  unique name is entered. The control then modifies the name and/or
  description of existing **Query** object.
- *Input recordset does not have a **Query** object associated with
  it* - The control clears and disables the query name and description.
  It then passes the input recordset (unchanged) to the output
  recordset.
- *Checking for unique **Query** name* - If the name of the **Query**
  object is not unique within the current "Queries" subfolder of the
  **QueryFolder** of the GeoWorkspace, an integer identifier is appended
  to the query name and incremented until a unique name is found.
