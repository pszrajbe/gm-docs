# LibraryConnection Object

### Description

A **LibraryConnection** is a local (that is, within a workspace)
reference to a *library* of objects stored outside the workspace. This
object provides the required functional support for providing an
inventory of objects from the underlying library object space. Each
**LibraryConnection** object is added to the **LibraryConnections**
collection of the **Document** object.

The **LibraryConnection** object has the following functional
characteristics:

- Provides the functionality to connect to an existing library object.
- Provides the functionality to create a new library object space in the
  underlying database.
- Provides the functionality to clean up the library object space. This
  cleanup act deletes all the library objects and the entire (metadata)
  layout of the library object space.
- Participates in the persistence of the active workspace on behalf of
  the library object. The persistent properties include connection
  information of the data source, the name of the library connection
  object, and so forth. This information is used to open the Library
  (Connection) when the workspace is activated.
