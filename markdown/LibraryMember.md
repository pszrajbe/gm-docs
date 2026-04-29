# LibraryMember

The **LibraryMember** object provides the essential information of an
object instance (that exists in the library database) acting as
leaf-node object in the Library object tree.

**Typelib:** PLSS   **ProgID:** GeoMedia.LibraryMember

+-------------------------------------+----------------------+---+
| Properties:                         |                      |   |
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

 
