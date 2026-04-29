# Item Method

### Description

The **Item** method returns the object or list member specified by the
index number. If the member object has a **Name** property, the **Item**
method accepts either the index number or the name of the member object
to return.

### Syntax 1

object.**Item(*Index*)**

### Syntax 2 (MenuBars or DockableControls object)

object.**Item(*vIndex*)**

### Syntax 3 (MenuItems object)

object.**Item(*nIndex*)**

### Elements

**object**

Required. A collection object. Select the **Applies To** button to
display a list of associated objects.

**Index**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description:*** The index number within the collection of the object
to return.

**vIndex** or **\>nIndex**(**MenuBars** and **MenuItems** collections)

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description:*** The index number within the collection or the name of
the object to return.

------------------------------------------------------------------------

**Note**: For the **DockableControls** collection this argument accepts
the ProgID of ActiveX control that the dockable window wrappers as the
index of the object to retrieve.

------------------------------------------------------------------------

### Return Value

***DataType***: Object\
***Description:*** The specified object from the collection

### Remarks
