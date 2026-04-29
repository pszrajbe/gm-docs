# MapContextEnabled Property

### Description

The **MapContextEnabled** property is **True** if the open map context
is enabled; otherwise it is **False**. Changing this property to
**True** or **False** enables or disables the open map context,
respectively. The default value is **False**.

### Syntax

object.**MapContextEnabled**

### Elements

**object**

Required. The **GMDigitizingTabletInterface** object.

### DataType

Read-Write Boolean

### Remarks

If the map context is not yet open, the value of **MapContextEnabled**
property is **False**. In this case, attempts to set the property to
**True** are ignored. The application should check the state of the
**MapContextOpen** property before changing this property.
