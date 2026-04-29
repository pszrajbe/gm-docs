# TransformBack Method

### Description

The **TransformBack** method accomplishes a reverse transformation from
target address into source address format.

### Syntax

object.**TransformBack(*v1, v2, \*result*)**

### Elements

**object**

Required. The **AddressTransformation** object.

**v1**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: Contains the address to be transformed as an array of
strings. Each string represents a corresponding target address element.

**v2**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: If not null or empty, contains the second part of an
intersection address, also as an array of strings.

**\*result**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Variant\
***Description***: On output, contains the address in the source address
format. Actually a pure Output parameter but marked as Input/Output
because of performance considerations. If the result is an Output
parameter, an array of strings should be allocated on every call of the
method. Making the parameter Input/Output avoids all but initial such
memory allocations. The method returns the address in the source address
format. The returned value is an array of strings representing source
address elements.
