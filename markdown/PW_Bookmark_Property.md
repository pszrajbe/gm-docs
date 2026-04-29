# Bookmark Property

### Description

The **Bookmark** property returns a bookmark in the selection object of
the feature that corresponds to the active feature. If the feature is
uninitialized, the variant returned is VT_NULL.

The **Bookmark** property also sets the feature to a specific physical
record in the underlying data source. The bookmark value must correspond
to the open selection recordset given as input in the creation process
of the feature. There are two ways of setting the physical record for a
feature. The first is using the **KeyAttributeValues** property, and the
second is using the **Bookmark** property. When setting either of these
properties, the other property is automatically updated. Please note
that to find the record based on a key(s) is more expensive to do than
to find a record based on a bookmark. When setting a key(s) or bookmark,
the feature transitions to an Initialized state.

### Syntax

object.**Bookmark**

### Elements

**object**

Required. The **GFeature** interface.

### DataType

Read/Write Variant

### Remarks

If the feature is uninitialized, an error is raised from the
**Bookmark** property.
