# Type Property

### Description

The **Type** property indicates that the association role class is one
of three types of relationships. The three supported types of
relationships are Owned, Owner, and Standard. The Standard relationship
is a simple relationship between two features; there are no behavioral
constraints on the relationship based on the **Type** property. For
Owner and Owned types of relationships, the operations and rules apply
an aggregation type of behavior between the two features.

### Syntax

object.**Type**

### Elements

**object**

Required. The **GAssociationRoleClass** interface.

### DataType

Read-Only
[AssociationRoleTypesConstants](PW_AssociationRoleTypesConstants.htm)

### Remarks

The returned string indicates the type of relationship.
