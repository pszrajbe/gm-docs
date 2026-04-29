# Transform Method

### Description

The **Transform** method performs a transformation from the source
address format to the target format.

### Syntax

object.**Transform(*\*source_address*)**

### Elements

**object**

Required. The **AddressTransformation** object.

**\*source_address**

***I/O***: Input/Output ***R/O***: Required ***DataType***: Variant\
***Description***: An array of Variant values. The array contains source
address elements extracted from a data source, for example, returned by
the **Value** property of the **GField** object of the GDO API. The
array size must be equal to the number of address elements in the source
address definition. On output, all array items are VARIANTs with their
types changed to VT_BSTR.

### Return Value

***DataType***: Long\
***Description***: Returns the number of resulting records in target
address format.

### Remarks

For example, an address is transformed into a pair of records if it is
an intersection address. The first record represents the first street,
and the second resulting record represents the crossing street.

In the following example, consider the source address of the form:

![](AddressTransformation.gif){vspace="0" hspace="0" border="0"}

And let the target address have the following elements: House number,
Street prefix, Street name, Street type, Street suffix, ZIP.

Then the **Address 1** produces a single record output: \"12\", \"\",
\"2ND\", \"ST\", \"12345\", (normal address), while **Address 2**
produces two records output: \"\", \"\", \"MAIN\", \"ST\", \"\", (normal
address) and \"\", \"\", \"1ST\", \"AVE\", \"\", (crossing street).

An address can also be parsed into multiple records if it includes
address elements for both left and right sides of the street and the
addresses for the sides differ.

In the following example, consider the source address of the form:

![](AddressTransformation2.gif){vspace="0" hspace="0" border="0"}

And let the target address be the same as in the previous example but
without the \'House number\'. Then the **Address 1** produces a single
record output: \"\", \"2ND\", \"ST\", \"12345\", (normal address), while
**Address 2** produces two records output: \"\", \"MAIN\", \"ST\",
\"67890\", (left-side address) and \"\", \"MAIN\", \"ST\", \"67891\",
(right-side address).

To obtain the resulting records, use the **GetTransformationResult** and
the **GetTransformationErrorInfo** methods.
