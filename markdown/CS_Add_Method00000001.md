[]{#ec36d8d5}

# Add (Links) Method

### Description

The **Links.Add** method creates a new **Link** object of a specified
type and adds it to the **Links** collection.

### Syntax

object.**Add(*name, type*)**

### Elements

**object**

Required. The **Links** object.

**name**

***I/O:*** Input ***R/O:*** ***DataType:*** String\
***Description:*** Name of the **Link** object to add. This name must be
255 characters or less and can include embedded spaces.

**type**

***I/O:*** Input ***R/O:*** ***DataType:*** Constant\
***Description:*** The type of link object being added to the
collection.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000100.htm) Select to display values for this
argument.

### Remarks

Typically, the last link added will be the definition of the alternate
coordinate system.
