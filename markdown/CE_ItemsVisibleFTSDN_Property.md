# ItemsVisible Property

### Description

The **ItemsVisible** property value determines what items are to be
populated in the treeview. The basic item types are categories,
warehouse connections, queries, spatial models, select sets, and
reference features.

### Syntax

object.**ItemsVisible**

### Elements

**object**

Required. The **FeatureTreeviewServiceDotNet** object.

### DataType

Read-Write, Bitmask (Integer)

### Remarks

Default value: 15 (Queries + Connections + Categories + Reference
Features). If no value is set for this property, the service will not
populate the treeview.

The following list of enum values specify the item types that can be
populated in the treeview:

- *gmitQueries* - 1\
- *gmitConnections* - 2\
- *gmitCategories* - 4\
- *gmitReferenceFeatures* - 8\
- *gmitSelectSet* - 16\
- *gmitSpatialModels* - 32\

These can be or-ed (\|) to populate the treeview with the respective
data items.

The contents in the treeview are subject to a combination of values of
this property and the **ReadOnlyVisible** and **GeometryTypesVisible**
properties.

When the select set bit is set, the select set node contains the
selected object\'s source node in the selected object\'s source
hierarchy. The bitmask setting of the **ItemsVisible** property is not
honored while populating the select set. The select set always shows all
items within the select set, regardless of the origin of the items.

Note that

FeatureTreeviewServiceDotNet

works with .NET controls.
