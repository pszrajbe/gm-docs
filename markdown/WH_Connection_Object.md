# Connection Object

### Description

The **Connection** object represents a single connection to a database.
Methods and properties for this object provide controls and information
about the connection. Methods for the **Connection** object provide the
following controls:

- Establish or break the database connection.
- Broadcast database changes to all recordset listeners.
- Create an originating pipe service.

Properties for the **Connection** object provide the following controls
and information:

- Return information from the connected database. This information
  includes the collating order, whether the database and the database
  schema accept updates, whether the database accepts transactions, and
  the database version.
- Extend the automation of the connected database to the Connection
  object.
- Set or get the connection source (database) location, the connection
  name, and connection information.
- Set or get the connection mode, spatial filter, and connection type.

### Remarks

The **Connection** object can be appended through the
**Connections**.**Append** method. To complete the connection, specify a
connection name, database location (set the **Connection**.**Location**
property), and call the **Connect** method.

For example:\
\
Dim objConnections As New Connections\
Dim objConnection As New Connection\
With objConnection\
   .Name = \"ConnectionName\"\
   .Type = \"Access.GDatabase\"\
   .Location = \"D:\\warehouses\\BatchPlotting.mdb\"\
   .Connect\
End With\
objConnections.Append objConnection\

After the connection is made, recordsets can be retrieved from the
database in one of two ways. The first way is to open a recordset
through the **Connection.Database.OpenRecordset** method. The second way
is to use the **Connection.CreateOriginatingPipe** method.

The **OpenRecordset** method is the standard GDO
**GDatabase**.**OpenRecordset** method and can be used to add, modify,
and delete information in the database independently of the application.
The originating pipe is used to create a recordset when other objects
(recordset listeners such as the Map View or Legend) need to receive
notification of changes to that recordset.
