# GetTransformationResult Method

### Description

The **GetTransformationResult** method retrieves a specified resulting
record and returns its type information.

### Syntax

object.**GetTransformationResult(*result_index, result*)**

### Elements

**object**

Required. The **AddressTransformation** object.

**result_index**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: A number between 1 and the value returned by the
**Transform** method.

**result**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Variant\
***Description***: An array of strings that represent the specified
result address record in target address format. The array size is equal
to the number of address elements in the target address definition.
Actually, this is a pure Output parameter, but it is marked as
Input/Output because of the performance considerations. If the result is
an Output parameter, an array of strings should be allocated on every
call of the method. Making the parameter Input/Output avoids all but
initial memory allocations.

### Return Value

***DataType***: enum TransformationResultType\
***Description***: Determines the retrieved address record
interpretation. See the **Remarks** for the list of values it can take.

### Remarks

*gmtrtNormal* identifies a normal address record.

*gmtrtCrossingStreet* identifies a crossing street address record.
Transformation of an intersection address can result in a pair of
records. The first record is normal, and the second record is a crossing
street.

*gmtrtLeftSideAddress* identifies an address that is applied to the
left-street side only. The reference dataset used to build the geocoding
index can include source addresses that define the left- and right-side
addresses differently. For example, if an input address includes both
the left-side ZIP code and the right-side ZIP code, it will be parsed
into a pair of records: The first record will have the
*trtLeftSideAddress* type, and the second will have the
*gmtrtRightSideAddress* type.

*gmtrtRightSideAddress* identifies an address that is applied to the
right-street side only.

*gmtrtError* identifies an invalid address record. An error has occurred
while producing the record. Further details can be retrieved by calling
the **GetTransformationErrorInfo** method.

*gmtrtLeftError* identifies an invalid left-side address record. This
error can only be returned for transformations which can output left-
and right-side addresses separately. Such transformations are used for
reference data processing. Further details can be retrieved by calling
the **GetTransformationErrorInfo** method.

*gmtrtRightError* identifies an invalid right-side address record. This
error can only be returned for transformations which can output left-
and right-side addresses separately. Such transformations are used for
reference data processing. Further details can be retrieved by calling
the **GetTransformationErrorInfo** method.
