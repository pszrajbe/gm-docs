# UnionPipe Object

### Description

The **UnionPipe** provides a pipe interface for concatenating input
recordsets. The **UnionPipe** receives a collection of input recordsets
that contain features that are concatenated to form the one output
recordset. The number of records in the output recordset is the sum of
the records in all of the input recordsets.

The pipe produces an output recordset of all of the records from all of
the input recordsets. The fields of the output recordset are determined
by the first recordset or by all fields of all of the input recordsets.

The output recordset of the **UnionPipe** is read-write if at least one
input recordset is read-write.
