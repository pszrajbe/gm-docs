# GTableDefs Object

### Description

The **GTableDefs** object is a collection of all stored **GTableDef**
objects belonging to a database. The following information and actions
are available through the methods and properties in this collection:

- Append new **GTableDef** objects to the collection
- Remove existing **GTableDef** objects from the collection
- Return the total number of **GTableDef** objects in the collection
- Point to a specific **GTableDef** object

### Remarks

To create a new **GTableDef** object, use the
**GDatabase**.[**CreateTableDef**](GD_CreateTableDef_Method.htm) method.
After creating and defining a new **GTableDef** object, the
**GTableDefs.[Append](GD_Append_Method.htm)** method must be used to
include the new table definition in the collection.

To delete a **GTableDef** object, use the
**GTableDefs.[Delete](GD_Delete_Method00000015.htm)** method.
