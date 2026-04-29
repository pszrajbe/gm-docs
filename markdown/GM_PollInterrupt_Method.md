# PollInterrupt Method

### Description

The **PollInterrupt** method returns a Boolean value indicating whether
a processing interrupt has been requested. If the return value is
**True**, a processing interrupt has been requested.

### Syntax

object.**PollInterrupt**

### Elements

**object**

Required. The **Application** object.

### Return Value

***DataType:*** Boolean\
***Description:*** Returns a **True** value if an interrupt has been
requested. Returns a **False** value if an interrupt has not been
requested.

### Remarks

The **PollInterrupt** method does not terminate the processing. It only
returns a value indicating if a request for processing termination has
been made. Therefore, code that terminates processing can be executed
conditionally based on the return value. For example, the
**PollInterrupt** method could be called during a loop. If the value is
**True**, the loop could be terminated.
