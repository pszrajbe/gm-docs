# GRecordset Object

### Description

A **GRecordset** object contains all database records that meet a
specified criterion. All **GRecordset** objects are constructed using
records (rows) and fields (columns). There are two types of
**GRecordset** objects as follows:

Dynaset - The result of a query that can have updatable records. Note:
Updatable records apply only to read-write connections. A dynaset-type
record set is a dynamic set of records that allows addition,
modification, or deletion of records from an underlying database table
(or tables). A dynaset-type record set can contain fields from one or
more tables in a database.

Snapshot - A static copy of a set of records typically used to locate
data or to generate reports. A snapshot-type record set can contain
fields from one or more tables in a database but cannot be updated.

Information about and manipulation of a **GRecordset** object is
performed through its methods and properties. Methods for the
**GRecordset** object allow the following controls:

- Create a new record set and close an open record set
- Add, delete, and edit records in the record set
- Update or cancel updates to an open record set
- Retrieve records from a record set that meet a specified criteria or
  retrieve multiple rows of a record set into an array
- Point to the first, last, next, or previous record meeting a specified
  criterion
- Point to the first or last record in a record set or point to the next
  or previous record relative to the current record

Properties for the **GRecordset** object provide the following
information and controls:

- Specify the location of the current record in the record set
- Determine if the record set accepts bookmarks, and, if so, set
  bookmarks
- Return the last modified record
- Return the name, total number of records, edit mode, and type of
  record set
- Returns information as to: whether the record set accepts updates,
  whether the current record is at the beginning or end of the record
  set, and if a match was found during the last find
- Extend the methods and properties of all **GField** objects (and its
  collection) owned by the current **GRecordset** object to the
  **GRecordset** object

------------------------------------------------------------------------

**Note:** Some methods and properties apply only to specific record set
types (such as a dynast record set). The individual method and property
topics describe the restrictions, if applicable.

------------------------------------------------------------------------

**GRecordset** objects are created through the
**GDatabase.[OpenRecordset](GD_OpenRecordSet_Method.htm)** method. This
method automatically adds the **GRecordset** object to the
**GRecordsets** collection object. The record set type (dynaset or
snapshot) is specified at creation as an argument of the
**OpenRecordset** method. After creation, the type cannot be changed;
however, it can be retrieved with the **Type** property.

------------------------------------------------------------------------

**Note:** Information about the structure of a base table, such as the
names and field data types of each **GField** and any **GIndex**
objects, is stored in a **GTableDef** object.

------------------------------------------------------------------------

### Remarks

The default property of a **GRecordset** is the **GFields** collection,
and the default property of a **GField** object is the
[**Value**](GD_Value_Property.htm) property.

If you open a **GRecordset** object containing no records, the **BOF**
and **EOF** properties are set to **True**, and the **GRecordset**
object\'s **RecordCount** property setting is 0. When you open a
**GRecordset** object that contains at least one record, the first
record is the current record and the **BOF** and **EOF** properties are
**False**; they remain **False** until you move beyond the beginning or
end of the **GRecordset** object by using the **MovePrevious** or
**MoveNext** method, respectively. **Note**: Always check to see if a
**GRecordset** object is empty before doing a move. You have to move
past the last record in a **Grecordset** to make the count valid. The
recommended method of determining whether a **GRecordset** is empty is
to examine the values of the **GRecordset.EOF** and **GRecordset.BOF**
properties; if both are **True**, the **GRecordset** is empty.
