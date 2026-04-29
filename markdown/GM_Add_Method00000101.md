# Add (MenuItem) Method

### Description

The **Add** method creates a **MenuItem** object and adds it to the
**MenuItems** collection. Optionally, a position within the collection
may be specified at which to insert the **MenuItem** object. This
position can be before or after a specified location within the
collection. A before index or an after index, but not both, must be
specified.

### Syntax

object.**Add(*bstrName, nCommandID, nLevel, nFlag, vBeforeIndex,
vAfterIndex*)**

### Elements

**object**

Required. The **MenuItems** object.

**bstrName**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name (**Name**) to appear on the menu for the new
**MenuItem**.

**nCommandID**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The command identification (**CommandID**) number for
the new **MenuItem**.

**nLevel**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The level (**Level**) within the menu hierarchy for
the new **MenuItem**.

**nFlag**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The type (**Flag**) of the new **MenuItem**.

**vBeforeIndex**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Long\
***Description:*** The index in the **MenuItems** collection before
which to insert the added **MenuItem** object.

**vAfterIndex**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Long\
***Description:*** The index in the **MenuItems** collection after which
to insert the added **MenuItem** object.

### Return Value

***DataType:*** **MenuItem** object\
***Description:*** A **MenuItem** object representing the new menu item.

### Remarks

Refer to the help on the individual **MenuItem** properties for more
information on how to assign values for these arguments.
