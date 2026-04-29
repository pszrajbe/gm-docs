# Queue Storage

Both dynamic and static queues are stored or persisted through the query
sub-folder system in the GeoWorkspace. The recordset associated with
each queue must trace its creation to an originating pipe or custom data
pipe. **GMQueuedEditControl** does not support queues with associated
recordsets created from **OpenRecordset**.

### Queues Stored in the Query Subfolder System

A new folder called *Queues* is created in the **QueryFolders**
collection. Top-level queues are stored in this folder with the
subqueues stored as subsets of the queue only one-level deep. The
**Query.PropertySet** property is used to store associated queue
metadata. A queue query object is required in order to store the queue
and subqueue metadata. The queue query object is obtained by using the
**SchemaProjectionPipe**.

![](qe_ovr_1.gif){style="border-style: none;
                                            margin-top: 0px;
                                            margin-bottom: 0px;
                                            margin-left: 0px;
                                            margin-right: 0px;"
border="0"}

### Static Queue Storage

Static queues are written to the database in a table.
**GMQueuedEditControl** maintains the table in the connection.
