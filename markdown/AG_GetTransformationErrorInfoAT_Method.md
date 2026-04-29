# GetTransformationErrorInfo Method

### Description

The **GetTransformationErrorInfo** method retrieves detailed information
about an address transformation error.

### Syntax

object.**GetTransformationErrorInfo(*result_index, \*error_code,
\*extra_info*)**

### Elements

**object**

Required. The **AddressTransformation** object.

**result_index**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: A number between 1 and the value that is returned by
the **Transform** method.

**\*error_code**

***I/O***: Output ***R/O***: Required ***DataType***: enum
TransformationErrorCode\
***Description***: See the **Remarks** for a list of values that this
parameter can take on output.

**\*extra_info**

***I/O***: Output ***R/O***: Required ***DataType***: Variant\
***Description***: See the **Remarks** for the possible values that this
parameter can take on output.

### Remarks

On output, the *error_code* parameter can take the following values:

*gmtecSuccess* is returned if the *result_type* returned for this record
by the **GetTransformationResult** method is not a *trtError*. The
*extra_info* parameter is empty.

*gmtecNotAString* is returned if an input address element cannot be
converted to a string, that is, if the **VariantChangeType** function
fails to convert the input value to a string. The *extra_info* parameter
contains the index of this address element.

*gmtecUnparsed* is returned if a parsing error has occurred. The
*extra_info* parameter contains the string on which the parsing error
has occurred.

*gmtecEmptyParserOutput* is returned if an input string was parsed into
a non-empty token sequence but no output records are defined for this
sequence in the Parsing Rules. The *extra_info* parameter contains the
input string.

*gmtecTooManyOutputRecords* is returned if an input string was parsed
into a non-empty token sequence and more than two output records are
defined for this sequence in the Parsing Rules. Such strings/Parsing
Rules are not currently supported by the object. The *extra_info*
parameter contains the input string.

*gmtecUndefinedRequiredAddressElements* is returned if some of the
required address elements are empty. The *extra_info* parameter contains
the index of the source address element that is required and empty.
