# Add (Accelerator) Method

### Description

The **Add** method creates an **Accelerator** object and adds it to the
**Accelerators** collection. This method appends the **Accelerator**
object to the end of the collection.

### Syntax

object.**Add(*nCommandID, sFlags, nKey*)**

### Elements

**object**

Required. The **Accelerators** object.

**nCommandID**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The command identification (**CommandID**) number for
the new **Accelerator** object.

**sFlags**

***I/O***: Input ***R/O:*** Required ***DataType:*** Integer\
***Description:*** The key or keys (**Flags**) to use with the key
assigned to the new **Accelerator** object.

**nKey**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The keyboard key (**Key**) for the new
**Accelerator** object.

### Return Value

***DataType:*** **Accelerator** object\
***Description:*** An **Accelerator** object representing the new
keyboard accelerator.

### Remarks

Refer to the help on the individual **Accelerator** properties for more
information on how to assign values for these arguments.

The properties can be modified after the **Accelerator** object is added
to the collection; however, modifications will not be in effect until
after the collection is updated.
