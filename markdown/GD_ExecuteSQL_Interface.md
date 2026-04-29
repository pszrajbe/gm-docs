# ExecuteSQL Interface

### Description

The **ExecuteSQL** interface provides an interface mechanism via GDO to
pass through non-select SQL statements to the **GDatabase** object for
efficient insert, delete, and update operations in the underlying
database. It also provides an interface mechanism to execute stored
procedures and specify input/output parameters. This lets client
software exploit native capabilities of Oracle within GeoMedia. With
this pass-through capability, bulk operations can be performed using a
single GeoMedia connection while wrapped in a single transaction to
improve data integrity.

The **ExecuteSQL** interface is returned from the call to
**GDatabase::GetExtension**. This interface allows the client to pass
through a non-select SQL statement---that is, any statement that
doesn\'t return data---to be executed in the underlying database. The
interface can also be used to construct an SQL statement with
input/output parameters; for example, to call a stored procedure. The
client sets a string property that is the SQL statement that the
database will execute. The string is in the form of an anonymous PL/SQL
block. The client must wrap the statement with \"begin\" and \"end\",
and include any parameters that will be used prefixed with a \':\'. The
client creates and appends any parameters to the parameters collection.
After the client makes a call to execute the statement, it can use the
**Value** property to return the updated value of the parameter. Each
call to **GDatabase::GetExtension** returns a new instance of the
**ExecuteSQL** extension, so multiple statements with parameters can be
created to execute different procedure calls.

Any data modifications in the database that result from calls to the
**ExecuteSQL** interface are not automatically logged by the server. If
notification is needed, the appropriate trigger(s) must be enabled in
the underlying database.

### Remarks
