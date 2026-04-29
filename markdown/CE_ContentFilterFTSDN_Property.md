# ContentFilter Property

### Description

The **ContentFilter** property conceptually acts as a filter on the
contents of individual first level nodes. Currently, the defined bitmask
values affect only the *Categories* node.

### Syntax

object.**ContentFilter**

### Elements

**object**

Required. The **FeatureTreeviewServiceDotNet** object.

### DataType

Read-Write Bitmask (Integer)

### Remarks

The following list specifies possible values for this mask. The names of
the constants indicate on which first level nodes they act. The
nomenclature of the constants is in the form:
gmcfm\<FirstLevelNode\>\<FilterAction\>.

The following list specifies the possible values for this mask:

- *gmcfCategoriesHideQuery* -- 1
- *gmcfCategoriesHideEmptyCategories* -- 2
- *gmcfReferenceFeaturesHideEmpty* -- 4
- *gmcfQueriesHideEmpty* -- 8
- *gmcfSelectSetHideEmpty* -- 16
- *gmcfSpatialModelHideEmpty* -- 32

The default value is 15. (This is a combination of
*gmcfCategoriesHideQuery* , *gmcfCategoriesHideEmptyCategories*,
*gmcfReferenceFeaturesHideEmpty*, and *gmcfQueriesHideEmpty*.)

These values can be or-ed. If the target first-level nodes are not
present in the tree, setting this property has no effect.

Note that

FeatureTreeviewServiceDotNet

works with .NET controls.
