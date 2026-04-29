# GDatabase Object

### Description

A **GDatabase** object is an open database. Information about and
manipulation of a **GDatabase** object is performed through its methods
and properties. Methods for the **GDatabase** object allow the following
controls:

- Create a new **GDatabase** object
- Open or close an existing **GDatabase** object
- Create a new **GTableDef** object or **GRecordset** object for the
  current **GDatabase** object

------------------------------------------------------------------------

**Note:** Information, controls, and extensions (such as fields and
indices) for table definitions and record sets are accessible through
the methods and properties for the **GTableDef** and **GRecordset**
objects (and their collections), respectively.

------------------------------------------------------------------------

- Begin, commit, or roll back a transaction to the current database
- Return an extension object

Properties for the **GDatabase** object provide the following
information about and controls for the database:

- Extend the methods and properties of all **GError**, **GTableDef**,
  and **GRecordset** objects owned by the current **GDatabase** object
  to the **GDatabase** object
- Return the collating order, name, GAliasTable (metatable) name, and
  version of the current database
- Determine if the current database accepts update, accepts schema
  changes, and supports transactions

Tables, recordsets, errors, fields, indices, and services used in the
database can be examined and controlled through the collection objects
owned by the **GDatabase** object.

### Remarks

A transaction method (**BeginTrans**, **CommitTrans**, or **Rollback**)
performs the transaction on all open **GDatabase** objects.
