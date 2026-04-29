[]{#31f867d9}

# Type Property

### Description

The **Type** property returns the type of the transformation object that
comprises the **Link** object. The link can be one of four types:
coordinate system, datum transformation, least-squares, and reference
space manager.

The **Type** property returns a constant value that was assigned to the
**Link** object when it was created. Select the **Constant** button for
a list of applicable constant values and their descriptions.

### Syntax

object.**Type**

### Elements

**object**

Required. The **Link** object.

### DataType

Read-only Constant

### Remarks

A **Link** object\'s type is specified as an argument of the
[**Links.Add**](CS_Add_Method00000001.htm) method during creation of the
link.
