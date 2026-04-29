# Library Object

### Description

The Library system enables the following:

- Persist the document (GeoWorkspace) objects outside of the active
  workspace in a variety of sources like GDO compatible databases .
- Connect to a persistent store (LibraryConnection) and "remote
  reference" objects from this store and use them in the active
  workspace.
- Persist the reference object information in the active workspace so
  that the active workspace connects to the library during the next load
  and can create the run-time state of each of the referenced objects.

Currently, certain GeoWorkspace objects can be stored in a
GDO-compatible database store. Based on its type, each such object is
grouped in a named collection of an object library. The object libraries
are persisted (as tables) in a named \"library storage space\" called
Library in the database. This capability provides a view of the
underlying library database so that any client component can browse the
objects that are available for remote loading. Additional
command/service components are available for loading objects from the
library to any target object space and vice versa.

Functional characteristics of a **Library** object:

- The **Library** object is not creatable.
- The main functionary role of **Library** object is to provide a
  browsing facility of all the objects available from the underlying
  library database for remote loading.
- The proxy (parent) **LibraryConnection** object controls the scope and
  lifetime of a **Library** object.
- The **Library** object does not participate in the workspace
  persistence. The parent **LibraryConnection** participates in the
  workspace persistence on its behalf.
- The **Library** object brings in the essential information of the
  underlying library database using two more objects, **LibraryFolder**
  and **LibraryMember**.
