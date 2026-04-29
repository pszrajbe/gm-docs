# GIndex Object

### Description

The **GIndex** object defines the order of records accessed from
database tables. The **GIndex** object also specifies whether duplicate
records are accepted. Methods and properties for the **GIndex** object
provide the following information about and controls for the index:

- Create a new **GField** object for the current index

------------------------------------------------------------------------

**Note:** Information and controls for the **GField** objects owned by
the current **GIndex** object are accessible through the methods and
properties for the **GField** objects (and its collection).

------------------------------------------------------------------------

- Extend the methods and properties of all **GField** objects owned by
  the current **GIndex** object to the **GIndex** object
- Return the name of the index and the number of unique values in the
  index
- Specifies if the index ignores null values, requires a non-null value,
  is a primary index, and if the index is unique to the table definition

**Creating or Deleting a New Index**

Use the **GTableDef.[CreateIndex](GD_CreateIndex_Method.htm)** method to
create a **GIndex** object, and then set the **GIndex** object\'s
properties to specify the index\'s characteristics. After creating and
defining the index\'s characteristics, use the
[**CreateField**](GD_CreateField_Method.htm) method to specify the
fields comprising the index and to set the properties of each **GField**
object included in the **GIndex** object. Then use the
**GIndex.GFields.Append** method to add the field(s) to the collection.

------------------------------------------------------------------------

**Note:** The [**Attributes**](GD_Attributes_Property.htm) property of
each **GField** object belonging to the **GIndex** object determines the
order of records returned.

------------------------------------------------------------------------

After creating the index and defining the fields in the index, the new
**GIndex** object must be appended to the **GIndexes** collection object
of the parent **GTableDef** object. Appending makes the new **GIndex**
object available for subsequent use. The
**GIndexes.[Append](GD_Append_Method.htm)** method adds the new
**GIndex** object to the collection (the
**GTableDef.[Updatable](GD_Updatable_Property.htm)** property must be
**True** to use this method).

To delete a **GIndex** object, use the
**GIndexes.[Delete](GD_Delete_Method00000015.htm)** method (the
**GTableDef.Updatable** property must be **True** to use this method).

**Modifying an Index**

Characteristics of the index are changed through the properties of the
**GIndex** object. To add fields to the index, use the **CreateField**
property. To delete fields, use the **GIndex.GFields.Delete** method. To
modify fields, use the properties of the **GField** objects that
comprise the index.

### Remarks

GIndexes are updated whenever records are added, modified, or deleted
from the parent **GTableDef** object.

A **GTableDef** object does not require indices. However, accessing a
specific record takes more time in an unindexed table than in an indexed
table. Conversely, because indices update automatically, too many
indices retard updates to the database.

If the data does not meet the requirements of the attributes specified
for the **GIndex,** the **GIndexes.Append** method produces a trappable
error. For example, a trappable error occurs when the
[**Required**](GD_Required_Property.htm) property is set to **True** and
there are null values in an indexed field.
