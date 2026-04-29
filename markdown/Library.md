# Library / LibraryMember / LibraryFolder

The **Library** object provides a browsing facility of all the objects
available from the underlying library database for remote loading.

**Typelib:** PLSS   **ProgID:**  GeoMedia.Library

+-------------------------------------+----------------------+---+
| Properties:                         |                      |   |
+-------------------------------------+----------------------+---+
| CatalogConnections                  | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| ColorSchemes                        | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| Connections                         | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| ColorSchemes                        | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| CoordSystemsMgr                     | CoordSystemsMgr      | r |
|                                     | Object               |   |
+-------------------------------------+----------------------+---+
| Legends                             | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| PropertySet                         | GMProperties Object  | r |
+-------------------------------------+----------------------+---+
| QueryFolder                         | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| SpatialFilters                      | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+
| StyleFolder                         | LibraryFolder Object | r |
+-------------------------------------+----------------------+---+

 

# LibraryMember

The **LibraryMember** object provides the essential information of an
object instance (that exists in the library database) acting as
leaf-node object in the Library object tree.

**Typelib:** PLSS   **ProgID:** GeoMedia.LibraryMember

+-------------------------------------+----------------------+---+
| Properties:                         |                      |   |
+-------------------------------------+----------------------+---+
| CompatibilityStatus                 | Long                 | r |
+-------------------------------------+----------------------+---+
| Description                         | String               | r |
+-------------------------------------+----------------------+---+
| Moniker                             | String               | r |
+-------------------------------------+----------------------+---+
| Name                                | String               | r |
+-------------------------------------+----------------------+---+
| Type                                | String               | r |
+-------------------------------------+----------------------+---+

The **LibraryMembers** object is a collection of **LibraryMember**
objects.

**Typelib:** PLSS   **ProgID:** GeoMedia.LibraryMembers

+-------------------------------------+----------------------+---+
| Properties:                         |                      |   |
+-------------------------------------+----------------------+---+
| Count                               | Long                 | r |
+-------------------------------------+----------------------+---+

 

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| Item                              | \[in\] Variant Index\             |
|                                   | \[out,retval\] LibraryMember      |
|                                   | Object ReturnValue                |
+-----------------------------------+-----------------------------------+

 

# LibraryFolder

Each top-level collection object in the library database is represented
as one [LibraryFolder]{style="font-weight: bold;"} object.

**Typelib:** PLSS   **ProgID:** GeoMedia.LibraryFolder

+--------------------------------------+------------------------+------+
| Properties:                          |                        |      |
+--------------------------------------+------------------------+------+
| CompatibilityStatus                  | Long                   | r    |
+--------------------------------------+------------------------+------+
| Description                          | String                 | r    |
+--------------------------------------+------------------------+------+
| LibraryMembers                       | GMCollection           | r    |
+--------------------------------------+------------------------+------+
| LibrarySubFolders                    | LibrarySubFolders      | r    |
+--------------------------------------+------------------------+------+
| Moniker                              | String                 | r    |
+--------------------------------------+------------------------+------+
| Name                                 | String                 | r    |
+--------------------------------------+------------------------+------+
| Type                                 | String                 | r    |
+--------------------------------------+------------------------+------+

 

 

 
