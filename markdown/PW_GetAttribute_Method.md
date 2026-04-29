# GetAttribute Method

### Description

The **GetAttribute** method creates **GAttribute** objects for a feature
whenever a feature class creates a new feature. While the
**GAttributeClass** object provides descriptive information about the
**GAttribute** object, every **GAttribute** object returned from this
function is bound to one feature and serves it by accepting or
retrieving the **GAttribute**\'s value.

### Syntax

object.**GetAttribute(*objDatabound, objGAttribute*)**

### Elements

**object**

Required. The **GAttributeClass** interface.

**objDatabound**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: Data-bound object that will be used to create a
**GAttribute**. The Attribute definition object will give this reference
to the new **GAttribute** object, so that the object has the possibility
to know about the data-bound object. This will allow the attribute to
access members of the data-bound object .

**objGAttribute**

***I/O***: Output ***R/O***: Required ***DataType***: **GAttribute**\
***Description***: New Attribute object.

### Remarks
