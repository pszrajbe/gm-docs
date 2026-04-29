# ContentFilter Property

### Description

The **ContentFilter** property filters the first-level nodes of the
treeview.

### Syntax

object.**ContentFilter**

### Elements

**object**

Required. The **GMFeatureComboboxInput** object.

### DataType

Read-Write Bitmask (Integer)

### Remarks

The default value is 14. (This is a combination of
*gmcfCategoriesHideEmptyCategories*, *gmcfReferenceFeaturesHideEmpty*,
and *gmcfQueriesHideEmpty*.)

The following list specifies the possible values for this mask:

- *gmcfCategoriesHideQuery* -- 1
- *gmcfCategoriesHideEmptyCategories* -- 2
- *gmcfReferenceFeaturesHideEmpty* -- 4
- *gmcfQueriesHideEmpty* -- 8
- *gmcfSelectSetHideEmpty* -- 16
- *gmcfSpatialModelHideEmpty* -- 32

The general format of these constant names is:
gmcf\<FirstLevelNode\>\<Action\>. These constants are defined in
**FeatureTreeViewService**.

These constants should be or-ed as needed. If the root node to which
these values apply is not present in the tree, setting this property has
no effect.
