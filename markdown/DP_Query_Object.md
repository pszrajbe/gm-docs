# Query Object

### Description

The **Query** object stores the name, description, and a pointer to a
recordset. The recordset data stored with the query can be applied to a
record legend entry or Data View during any work session.

Properties for the **Query** object provide the following controls and
information for a query:

- Return the record set associated with the query.
- Provide a description and name for the query.

**Creating a Query object**

Create the **Query** object through the **GetExtension** method of the
**GRecordset** object as follows:

Dim Query As Query, RS As GRecordset\
Set Query = RS.GetExtension(\"Name\")

Because the **GRecordset**.**GetExtension** method creates the **Query**
object, use an **OriginatingPipe** object to generate the recordset.
Recordsets created through the **OpenRecordset** method do not support
extensions. Furthermore, the **Connection** object that generates the
**OriginatingPipe** object, must be created through the
**Connections**.**Append** method.

After the **Query** object is created, the stored recordset can be
returned through the [**Recordset**](DP_Recordset_Property.htm)
property. Note that the **Recordset** property is a read-only property,
and thus cannot be used to assign a recordset to the **Query** object.

**Storing a Query object**

To store a query with the document (in the context of the GeoMedia
framework), append the **Query** object to a
**QueryFolder**.[**Queries**](DP_Queries_Object.htm) collection. The
**QueryFolder** object can be created and appended to the
**QuerySubFolders** collection.

**Displaying Data Stored by a Query object**

The **Query** object does not retrieve and display feature information.
Instead, it specifies and stores the criteria for creating the record
set to display. Use the methods and properties for the **Legend** and
**Legends** objects to retrieve and display feature data.

**Adding a Query to a Category QueryFolder**

Adding a query to a category queryfolder requires a few additional
steps; simply appending a query to a queryfolder is not sufficient.

The query to be appended should be created from
**SchemaProjectionPipe\'s** output recordset. Also,
**Query.PropertySet** should be updated to be *category aware*.
Otherwise, a warning message is displayed upon invoking the **Warehouse
\> Categories** command, even though the query has been appended
programmatically.

` 'Sample code to add a new GMProperty to a Query object and use categories.`\
\
`'objQry should be created from SPP's output recordset.`\
`Set Qry = spp.OutputRecordset.GetExtension("Name")`\
\
`Set objprop = New GMProperty`\
`objprop.Name = "gmcatQueryType"`\
`objProp.value = gmqtFeatureClass 'query type -- gmqtFeatureClass = 0, gmqtQuery = 1`\
`objQry.Propertyset.Append objProp`\

### Remarks

A strongly-typed **Query** object will cause a compiler error if you
attempt to append a **GMProperty** object to the Query\'s
**PropertySet** collection. The reason for this behavior is that the
**Query** object\'s default interface for a **PropertySet** is the
**ExtendedPropertySet** object, which does not support the **Append**
method. On the other hand, the **GMProperties** interface, which is also
implemented on the **Query** object, does support the **Append** method.
The solution is to use the following statements, and the
**objProperties.Append** method will be able to be used:

` Dim objProperties as GMProperties`\
`set objProperties = objQuery.PropertySet`\
