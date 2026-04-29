# RemoveAll Method

### Description

The **RemoveAll** method removes all links in the **TransLinks**
collection.

### Syntax

object.**RemoveAll**

### Elements

**object**

Required. The **TransLinks** object.

### Remarks

The **RemoveAll** method only removes the links from the **TransLinks**
collection. The **Link** objects are not deleted and still exist in the
**Links** collection.

Once all links are removed, the links in the chain can no longer be
accessed from the chain. If the code needs to reuse links in the chain
in rebuilding this or other chains, references to these links must be
made elsewhere before **RemoveAll** is called.
