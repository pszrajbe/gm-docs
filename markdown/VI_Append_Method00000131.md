# Append Method

### Description

The **Append** method adds an existing **Legend** object to the end of
the **Legends** collection.

### Syntax

object.**Append(*pObject*)**

### Elements

**object**

Required. The **Legends** collection object.

**pObject**

***I/O***: Input ***R/O:*** Required ***DataType:*** Legend Object\
***Description:*** The **Legend** object to add to the collection.

### Remarks

Before appending a **Legend** object to the collection, create a
**Legend** object with the **CreateObject** or
**Application**.**CreateService** command. After creating the object,
set the legend properties and append one or more legend entry objects to
the **Legend**.**LegendEntries** collection.

The **Name** property of the **Legend** object must be set before
appending it to the **Legends** collection.
