# Document Object

### Description

The **Document** object represents a single GeoMedia workspace. All
items stored in a GeoWorkspace may be found in the object hierarchy
somewhere below the **Document**. Methods and properties of this object
provide controls about and write to and return information from the
workspace. **Document** methods provide the following controls:

- Save the workspace or save the workspace to a new file.
- Close and refresh the display of the workspace.
- Create a new Data Window or Map Window.

**Document** properties provide the following controls for and
information about the workspace:

- Return workspace file information. This information is extracted from
  the operating system and includes: file path (including and excluding
  the filename), read-write mode, and so forth.
- Set the background, selected objects, handle, and highlighted objects
  colors.
- Specify the workspace name and title.
- Extend automation for QueryFolder, StyleFolder, color schemes,
  connections, selected objects, coordinate system managers, spatial
  filter, legends, master legend, windows, CatalogConnections, and
  LibraryConnections to the **Document** object.

Styles, like legends, need not have a name. However, as soon as a legend
is to be made available for broader user (with the **Name Legend**
command) it must be stored in the document-level **Legends** collection
and given a name that uniquely identifies it. Styles can now be given a
name also. The central storage for styles is the **StyleFolder** object,
accessed through the **Document.StyleFolder** property. This is akin in
nature to the **Document.QueryFolder** object, with each holding and
managing a hierarchical set of styles and queries, respectively.

The hierarchy for the **StyleFolder** is much like the hierarchy of the
**QueryFolder**, and, as with the **QueryFolder**, the **StyleFolder**
is a read-only property. The **StyleFolder** has a name property for the
folder, and it has two collections that it holds onto. The first is a
collection of **StyleFolder** objects, and the second is a collection of
**StyleDefinition** objects. The **StyleFolder** also has a parent
property for traversing the hierarchy.

The **LibraryConnections** collection is a property to facilitate remote
referencing of objects from other persistent stores of GeoWorkspace
objects. These libraries are currently stored in GDO-compliant
databases. The **LibraryConnection** acts as a proxy for the underlying
object library. The **LibraryConnections** collection object
participates in the workspace persistence, along with the parent
**Document**. Each **LibraryConnection** object in the parent collection
also participates the workspace persistence by saving the essential
connection information of the associated library so that it can load the
library object back into memory, as necessary, when the workspace is
activated.

The **MasterLegend** property is now private (hidden from the user). In
order to avoid loss of user data, that **MasterLegend** object is
appended to the **Legends** collection for public access. When appended,
it is given the name *MasterLegend*, or, if that name is already taken,
*MasterLegend* where is an incremented number beginning with 1 that
generates a unique name within the **Legends** collection. This appended
legend is also designated as the master legend of the GeoWorkspace by
adding an extended property to **Document.PropertySet** called
*MasterLegendName*.

Named spatial filters are stored through the **Document.SpatialFilters**
collection object. The active spatial filter is stored through the
**Document.SpatialFilters.Default** property.

*Reference features* provide a visual reference system for defining
spatial filters. Spatial filter reference features are feature classes
that are not subject to spatial filtering. Reference feature definitions
are stored through the existing query folder system, found at
**Document.QueryFolder**. Specifically, there is a *ReferenceFeatures*
query folder defined at the root. Within this folder, each reference
feature is represented as a **Query** object. Its representation is
identical to that of its sibling in the *Features* query folder, except
that the **OriginatingPipe** never has a spatial filter, and there is an
extended property named *ReferenceFeature* in the **Query.PropertySet**,
with a value of True.

### Remarks

Use the **Application.New** method to create a workspace and the
**Application.Open** method to open an existing workspace.
