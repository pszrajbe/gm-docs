# QueryFolder Property

### Description

The **QueryFolder** property specifies the **QueryFolder** object to
which the query is appended.

### Syntax

object.**QueryFolder**

### Elements

**object**

Required. The **GMQueryStorage** object.

### DataType

Read-Write **QueryFolder** object

### Remarks

If this property is not set, the query name and description are still
editable. However, they are not appended to the query folder and
uniqueness checking performed on the name.
