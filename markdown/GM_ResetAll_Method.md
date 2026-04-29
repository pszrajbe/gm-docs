# ResetAll Method

### Description

For the **Accelerators** object, the **ResetAll** method reloads the
accelerator table with the pre-defined keyboard accelerators. This
method destroys all customized accelerators stored in the registry.

For the **MenuBar** object, the **ResetAll** method reverts the active
**MenuBar** object to its pre-defined state; that is, the **MenuBar**
object contains the original **MenuItem** objects. This method destroys
all **MenuItem** objects added to the **MenuItems** collection and
returns the properties of all modified **MenuItem** objects to their
preset values.

### Syntax

object.**ResetAll**

### Elements

**object**

Required. The **Accelerators** or **MenuBar** object.

### Remarks
