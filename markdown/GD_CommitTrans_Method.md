# CommitTrans Method

### Description

The **CommitTrans** method commits a transaction. The **CommitTrans**
method commits a transaction for all open **GDatabase** objects

### Syntax

object.**CommitTrans**

### Elements

**object**

Required. The **GDatabase** object.

### Remarks

This **CommitTrans** method should only be used if the **Transactions**
property is **True** and the **BeginTrans** method has been applied.
Using the **CommitTrans** method without having first used the
**BeginTrans** method results in an error. Using the **CommitTrans**
method with the **Transactions** property set to **False** does not
produce an error; however, it results in the method being ignored.
