# GenerateUniqueQueueName Method

### Description

The **GenerateUniqueQueueName** method returns a unique queue name given
a seed queue name specified by the *strSeedQueueName* string.

### Syntax

object.**GenerateUniqueQueueName**(*strSeedQueueName*)

### Elements

**object**

Required. The **GMQueueOutput** object.

**strSeedQueueName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String***\
Description***: The seed queue name.

### Return Value

String

### Remarks

If the defined queue does not exist, *strSeedQueueName* string is
returned for the unique queue name. If the given *strSeedQueueName*
string is an existing queue name, the *strSeedQueueName* string is
appended a number (starting at "1") until a unique queue name is found.
The **Application** property must be set before calling this method.
