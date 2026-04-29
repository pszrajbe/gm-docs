# Links Object

### Description

A collection of **Link** objects. The following information and actions
are available through the methods and properties in this collection:

- Create and add a **Link** object to the collection.
- Delete a specific **Link** object or all **Link** objects.
- Return a count of all **Link** objects in the collection and point to
  a specific **Link** object.

### Remarks

An **AltCoordSystemPath** object creates and deletes **Link** objects
and manages their persistence through its **Links** collection. An
**AltCoordSystemPath** object manages its transformation path using its
**TransLinks** collection. **Link** objects appended to an
**AltCoordSystemPath**'s **TransLinks** collection must belong to its
**Links** collection.
