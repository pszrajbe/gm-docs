# QueryFolder Object

### Description

The **QueryFolder** object represents both a query folder and a query
sub-folder in the query hierarchy. If the **QueryFolder** object is the
object automatically created and assigned to the **QueryFolder**
property, then the **QueryFolder** object is the top-level object in the
query hierarchy. If the **QueryFolder** object is a member of a
**QueryFolders** collection, then it is a sub-folder.

A **QueryFolder** object has a name and a description. It also contains
a **Queries** collection object and a **QueryFolders** collection
object. If the **QueryFolder** object is the top-level object, its
**QueryFolders** collection is automatically populated with three
**QueryFolder** objects (sub-folders). These sub-folders are named
Queries, Features, and Images. Additional **QueryFolder** objects can be
appended to this collection.

Properties for the **QueryFolder** object provide the following controls
and information:

- Set or return the name of the query folder.

- Set or return a description of the query folder.

- Return a pointer to the **QueryFolders** collection owned by the
  **QueryFolder** object.

- Return a pointer to the **Queries** collection owned by the
  **QueryFolder** object.

  *Reference features* provide a visual reference system for defining
  spatial filters. Spatial filter reference features are feature classes
  that are not subject to spatial filtering. Reference feature
  definitions are stored through the existing query folder system, found
  at **Document.QueryFolder**. Specifically, there is a
  *ReferenceFeatures* query folder defined at the root. Within this
  folder, each reference feature is represented as a **Query** object.
  Its representation is identical to that of its sibling in the
  *Features* query folder, except that the **OriginatingPipe** never has
  a spatial filter, and there is an extended property named
  *ReferenceFeature* in the **Query.PropertySet**, with a value of True.

  See [Categories - Object Model and
  Persistence](DP_Categories_system.htm) for information on how the
  Categories system uses the **QueryFolder** object.

### Remarks

The query hierarchy can be set up to go as many levels as needed.
Additional sub-folders can be appended to its **SubFolders** collection.
For example, a "Daily Queries" and a "Weekly Queries" folders can be
created under the "Queries" sub-folder.

To add a feature class that is to be spatially filtered to the legend,
use the following steps:

Before creating a recordset via an OriginatingPipe, check the
\'Features\' QueryFolder for an existing entry for that feature class.

If one exists, use the associated recordset, using Notification to
re-open it since the application may have closed it. Otherwise use the
OriginatingPipe to create a new one.

Pass the recordset through a CSSTransformPipe.

When adding to the Legend using the transformed recordset, check for an
existing entry. If one exists, copy it as a new entry, setting any
different properties such as style, visibilty, and so forth; otherwise,
add a new entry.

Add an entry in the \'Features\' QueryFolder using the untransformed
recordset if one does not already exist.
