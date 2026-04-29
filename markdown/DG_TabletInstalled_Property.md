# TabletInstalled Property

### Description

The **TabletInstalled** property is **True** if a digitizing device with
a Wintab-compliant driver has been installed on the local workstation;
otherwise, this property is **False**. This property must be accessed by
the calling application before it references any other properties of the
GM **DigitizingTabletInterface** object. The default value is **False**.

### Syntax

object.**TabletInstalled**

### Elements

**object**

Required. The **GMDigitizingTabletInterface** object.

### DataType

Read-only Boolean

### Remarks

Accessing this property when a tablet has been installed also activates
the internal connection of the **GMDigitizingTabletInterface** object to
the tablet.
