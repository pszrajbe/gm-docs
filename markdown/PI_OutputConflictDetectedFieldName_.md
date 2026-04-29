# OutputConflictFieldName Property

### Description

The **OutputConflictFieldName** property specifies the name of the
output status field containing a Boolean status value that indicates the
existence of conflicts.

### Syntax

object.**OutputConflictFieldName**

### Elements

**object**

Required. The **ConflictDetectionPipe** object.

### DataType

Read-Write String

### Remarks

This is a required property.

The output values are Booleans. True is set for conflicting geometries,
False is set for non-conflicting geometries or null geometries, and a
Null value will be set for invalid---geometry or types for which
conflict detection is not supported.
