# QueryFolder Property

### Description

The **QueryFolder** property holds library members for all **Query**
objects in the Library, including both user-defined queries and category
definitions.

### Syntax

object.**QueryFolder**

### Elements

**object**

Required. The **Library** object.

### DataType

Read-only **LibraryFolder**

### Remarks

This folder is hierarchical: it contains both library members and
library subfolders. Two subfolders are provided, named *Queries* and
*Categories*. The *Queries* subfolder is in turn flat; it contains only
library members and no library subfolders. The *Categories* subfolder is
itself hierarchical, and is capable of nesting indefinitely.
