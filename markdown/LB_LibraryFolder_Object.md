# LibraryFolder Object

### Description

Functional characteristics of a **LibraryFolder** object:

- The **LibraryFolder** object is not creatable.
- Each top-level collection object in the library database is
  represented as one **LibraryFolder** object.
- The **LibraryFolder** object is strictly read-only. It is not possible
  to manipulate the contents of this object.
- Each **LibraryFolder** can be uniquely identified by a name in its
  parent collection.
- The **LibraryFolder** object supports nesting. That is, each
  **LibraryFolder** can in turn contain a collection of
  **LibraryFolders** objects to support object hierarchies.
- The **LibraryFolder** object supports additional collection objects
  that contain a collection of **LibraryMember** objects, with each
  **LibraryMember** object holding information about each object
  instance of an object type that exists in the library database.
- The **LibraryMembers** collection is strictly read-only. It is not
  possible to manipulate the contents of this collection.
