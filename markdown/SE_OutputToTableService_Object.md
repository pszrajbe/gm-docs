# OutputToTableService Object

### Description

**OutputToTableService** allows the following operations on a read/write
warehouse:\

- Creating a table
- Appending records to a table
- Updating records in a table
- Appending and updating records in a table

Though technically a service, **OutputToTableService** can also be
thought of as a terminating pipe. Like any other service, it is
terminated once the command using the service is through with it. Thus,
it is not persisted within a session, while pipes normally are.

### Remarks

**Setting the Commit Interval**

**Note:** The ability to set the commit interval is most beneficial for
Oracle databases, although the commit interval will affect Access and
SQL Server databases as well.

Some databases benefit if the records are committed in batch, rather
than one at a time. The service lets you specify the commit interval
value using a registry key, as explained below. This key is used to
specify the interval in terms of the number of updated records since the
last commit, after which updates (adding a new record or editing an
existing record) will be committed to the database.

The following registry key is used to specify the commit interval value:

- HKLM-\>Software-\>Intergraph-\>Applications-\>OTTSCommitInterval

If the registry key is not present, the service creates the key with the
default value of 500. The valid value for this key is any integer value
greater than or equal to 1. If this registry key is defined with invalid
values, the default value of 500 is used.

If the commit interval is 1, the service commits each recordset update
immediately. If the commit interval is greater than 1, the service
commits recordset updates only at an interval when the number of
recordset updates since the last commit becomes equal to the specified
commit interval. If the commit interval specified is greater than the
total number of recordset updates made, the commit operation will be
done only once after processing all the recordset updates.

If the commit fails on any batch of updates, the previously written
updates are retained, but the current batch is rolled back, and errors
are logged in the log file.

The optimal commit interval depends on the target database
configuration.

**Handling the Picklist Definitions**

Picklist definitions for the source fields are transferred along with
all other GeoMedia metadata about a field. If a picklist definition
references a table that is another feature class, then you are required
to select that referenced feature class for output. The definition of
the picklist is transferred to the output connection but until the
referenced feature class is also output, the picklist is not functional.
However if a picklist definition references a table that is not a
feature class, then that table is automatically copied, along with the
picklist definition, during the output of the feature class.

The picklist table name and field names may be adjusted according to the
target connection type, for example by conversion to uppercase (for
Oracle) or to lowercase (for PostGIS), or by the prefixing of a schema
name (for both Oracle and PostGIS if the default schema is not
'public'). If the table name and field names are renamed for an input
source feature class that is a part of a picklist definition, or if the
source feature class that is a part of the picklist definitions is not
output, the picklist definition in the target connection may be orphaned
or incorrectly defined. In such cases, the log file GMOTTS.log contains
information or warning messages related to picklist definition handling.
GeoMedia tools (e.g. Feature Class Definition command or Database
Utilities) and/or other database administration tools can be used to
correct the picklist definitions in the target connection.
