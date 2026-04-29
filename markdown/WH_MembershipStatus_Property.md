# MembershipStatus Property

### Description

The **MembershipStatus** property returns the status of an
**OriginatingPipe** object\'s recordset concerning database changes. If
this property returns a value of 0, there have not been any changes to
the database that affect the output recordset. A non-zero value
indicates that there may be database changes that affect the output
recordset (such as deletions, modifications, and so forth).

### Syntax

object.**MembershipStatus**

### Elements

**object**

Required. The **Notification** object.

### DataType

Read-only long

### Remarks
