# ReferenceFeaturesVisible Property

### Description

The **ReferenceFeaturesVisible** property, if True, shows an entry
labeled \"Reference Features\" at the top level of the tree, after
Categories, Queries and Spatial Models, and before Connections. On the
second level, the connections whose feature classes are designated as
Reference Features are displayed. Each of these connection nodes, in
turn, have the reference feature class nodes as children.

### Syntax

object.**ReferenceFeaturesVisible**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

### DataType

Read-Write Boolean

### Remarks

The default value is False.

See [Note on Refresh Behavior](CT_GMFeatureComboboxInput_Object.htm).
