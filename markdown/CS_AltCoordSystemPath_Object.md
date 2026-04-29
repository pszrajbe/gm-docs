# AltCoordSystemPath Object

### Description

The **AltCoordSystemPath** object contains a chain of transformations to
an alternate **CoordSystem** object. The **AltCoordSystemPath** object
provides a transformation pathway between the base CoordSystem of the
**CoordSystemsMgr** object that contains it and another (alternate)
coordinate system. Methods for the **AltCoordSystemPath** object provide
the following capabilities:

- Transform a single point or an array of points between the two
  coordinate systems.
- Determine if a transformation between the two coordinate systems is
  valid.
- Rebuild the transformation chain to account for changes in either
  coordinate system.

Properties for the **AltCoordSystemPath** object return the following
information:

- The **Links** collection object contained within the
  **AltCoordSystemPath** object.
- The **TransLinks** collection object contained within the
  **AltCoordSystemPath** object.

### Remarks

An **AltCoordSystemPath** object creates and deletes **Link** objects
and manages their persistence through its **Links** collection. An
**AltCoordSystemPath** object manages its transformation path using its
**TransLinks** collection. **Link** objects appended to an
**AltCoordSystemPath**'s **TransLinks** collection must belong to its
**Links** collection.
