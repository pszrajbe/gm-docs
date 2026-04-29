# AttachTableService Object

### Description

The **AttachTableService** object provides a service for attaching
external tables (from ODBC or ISAM databases) as local tables. This
object presents and handles external tables the same way as local tables
within the client application.

### Remarks

This functionality only supports attaching tables to a read/write Access
database. Like other services, the **AttachTableService** object does
not persist within a session. However, the database stores definitions
of the attached tables. They are available to every connection made to
that database.
