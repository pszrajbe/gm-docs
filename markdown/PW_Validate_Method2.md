# Validate Method

### Description

The **Validate** method validates the feature by traversing to each of
its attributes, roles, and rules. For each object, the **Validate**
method is invoked to verify the validity of the object. The result of
the evaluation is true if the validation succeeds, or false if it fails.
Validation can be either deep or shallow based on the first parameter.
If shallow, it will only validate itself and not its subcomponents.

Note that the purpose of this method is to validate the integrity of the
data represented by this feature object, as defined by the underlying
rules that were defined for the feature class. The shallow option is not
as useful for this purpose.

### Syntax

object.**Validate(*enumDeepOrShallow, vReasons*)**

### Elements

**object**

Required. The **GFeature** interface.

**enumDeepOrShallow**

***I/O***: Input ***R/O***: Required ***DataType***:
[TraversalConstants](PW_TraversalConstants.htm)\
***Description***: Indicates whether or not to traverse the
subcomponents for validity.

**vReasons**

***I/O***: Output ***R/O***: Required ***DataType***: Variant\
***Description***: Returned reasons indicating invalidity.

### Return Value

***DataType***: Boolean\
***Description***: True if feature is valid.
