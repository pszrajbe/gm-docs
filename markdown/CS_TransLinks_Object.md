# TransLinks Object

### Description

The **TransLinks** collection object is an ordered collection of
**Link** objects representing the transformation path. The following
information and actions are available through the methods and properties
in this collection:

- Append a **Link** object to the collection.
- Remove all **Link** objects from the **TransLinks** collection.
- Return a count of all **Link** objects in the collection and point to
  a specific **Link** object.

### Remarks

Link objects are created by the
[**Links.Add**](CS_Add_Method00000001.htm) method. An
**AltCoordSystemPath** object creates and deletes **Link** objects and
manages their persistence through its **Links** collection. An
**AltCoordSystemPath** object manages its transformation path using its
**TransLinks** collection. **Link** objects appended to an
**AltCoordSystemPath**'s **TransLinks** collection must belong to its
**Links** collection.
