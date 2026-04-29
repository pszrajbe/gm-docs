# RecordSetObject Object

### Description

The **RecordSetObject** object is an item in the **DisplayedObjects**
collection that was created during a locate by region operation. The
**RecordSetObject** is basically a **TransientRecordset** created
through a **UnionPipe** object (which contains all records found during
the locate by region operation).

Methods and properties of the **RecordSetObject** return information
about the object. Methods provide the following information:

- Remove objects from the collection.
- Return a value indicating if an object is a member of the collection.
- A Boolean value indicating if two objects reference the same record in
  a record set

Properties provide the following information:

Return the number of objects in the collection.

Return the recordset containing the located feature data.

Return the name of the recordset\'s geometry field.

Return the type of GMObject.
