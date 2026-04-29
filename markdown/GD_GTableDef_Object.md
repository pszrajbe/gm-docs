# GTableDef Object

### Description

The **GTableDef** object is the stored definition of a database table.
Information about and manipulation of a **GTableDef** object is
performed through its methods and properties. Methods for the
**GTableDef** object allow the following controls:

- Create a new **GField** object for the current table definition
- Create a new **GIndex** object for the current table definition

Properties for the **GTableDef** object provide the following
information about and controls for the table definition:

- Extend the methods and properties of all **GField** and **GIndex**
  objects owned by the current **GTable** object to the **GTable**
  object
- Return the creation date, name, and total number of records contained
  in the current **GTableDef** object
- Determine if the definition of the current **GTableDef** object can be
  modified

**Creating or Deleting a new table definition**

To create a new **GTableDef** object, use the
**GDatabase**.[**CreateTableDef**](GD_CreateTableDef_Method.htm) method
and then set the new table definition\'s properties. After the creating
and defining of a new **GTableDef** object, use the
**GTableDefs.[Append](GD_Append_Method.htm)** method to include the new
table definition in the collection.

To delete a **GTableDefinition** object, use the
**GTableDefs.[Delete](GD_Delete_Method00000015.htm)** method.

**Modifying a table definition**

To add fields to the **GTableDef** object, use the
[**CreateField**](GD_CreateField_Method.htm) method. To edit existing
fields of the **GTableDef** object, use the properties and methods for
the **GField** objects owned by the **GTableDef** object. To remove a
field, use the [**Delete**](GD_Delete_Method00000015.htm) method for the
**GFields** collection object owned by the **GTableDef** object.

### Remarks

The default collection of a **GTableDef** object is the **GFields**
collection.

A specific **GTableDef** object in the **GTableDefs** collection is
accessible by its **Name** property setting. The following example shows
the syntax for accessing a specific **GTableDef** object:

GDatabase.GTableDefs(\"name\")
