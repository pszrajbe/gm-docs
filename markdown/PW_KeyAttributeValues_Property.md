# KeyAttributeValues Property

### Description

The **KeyAttributeValues** property returns a list of key values for the
key attributes. The order of the values is in the same order as the list
of **KeyAttributeNames** on the feature class. If a single
**KeyAttributeName** is given in the feature class, the variant returned
is not an array of variants, but instead is a variant containing the key
value. If the feature is uninitialized, the variant returned is VT_NULL.
If the feature class does not have **KeyAttributeValues**, the
**KeyAttributeValues** property returns a failure when trying to get it.

The **KeyAttributeValues** property also sets the feature to a specific
physical record in the underlying data source. The key\'s value is
either an array of variants or just a single variant, depending on the
number of **KeyAttributeNames** in the feature class object. The array
is ordered in the same way that the **KeyAttributeNames** property is
ordered. There are two ways of setting the physical record for a
feature: using the **KeyAttributeValues** property or using the
**Bookmark** property. When setting either of these properties, the
other property is automatically updated. Please note that to find the
record based on a key(s) is more expensive than to find a record based
on a bookmark. When setting a key(s) or bookmark, the feature
transitions to an Initialized state. If the feature class does not have
**KeyAttributeValues**, the **KeyAttributeValues** property always
returns a failure when trying to set it.

### Syntax

object.**KeyAttributeValues**

### Elements

**object**

Required. The **GFeature** interface.

### DataType

Read/Write Variant

### Remarks
