# KeyAttributeNames Property

### Description

The **KeyAttributeNames** property is used to return a variant that
contains an ordered list of all the names for the key attributes of the
feature class. This list can be thought of as being the same list that
makes up a unique index. This property is not required, but is strongly
recommended. If no key(s) exists for the selection, the feature class
and the feature instance are in a read-only state.

### Syntax

object.**KeyAttributeNames**

### Elements

**object**

Required. The **GFeatureClass** interface.

### DataType

Read-Only Variant

### Remarks

If there is just one key field, the name is returned as a string rather
than an array.
