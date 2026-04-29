# StyleFolder Object

### Description

The **StyleFolder** object lets you store named styles in a collection.
A **StyleFolder** object is a property of the GeoMedia **Document**
object.

The **StyleFolder** object lets you supply named styles to the user. The
**StyleFolder** object has a **Name** property, which defines the folder
name. The object contains two collection objects which hold
**StyleDefinition** and **StyleFolder** objects. The **Styles**
collection object is a homogeneous collection of **StyleDefinition**
objects. The **StyleSubFolders** collection object is a homogeneous
collection of **StyleFolder** objects. An object in either collection
can be referenced by name or by a numeric index value. The collections
are not ordered.
