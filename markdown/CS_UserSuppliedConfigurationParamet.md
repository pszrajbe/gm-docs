# UserSuppliedConfigurationParameters Property

### Description

The **UserSuppliedConfigurationParameters** property specifies the
user-supplied transformation object which will be used to supply the
datum transformation functionality, along with any other parameters
which are required to configure the user-supplied object.

The string assigned to this property must be an alpha-numeric character
string that consists of a semicolon-delimited sequence of name-value
pairs in the form of "name=value;". The first such name-value pair is
required to have the name "ProgID," and its value specifies the ProgID
for a user-created object which supplies the user-supplied datum
transformation and has properties and methods conforming to the
**IGMUserSuppliedTransformation** interface specification.

### Syntax

object.**UserSuppliedConfigurationParameters**

### Elements

**object**

Required. The **DatumTransformation** object.

### DataType

Read-write String

### Remarks

This property is only valid when the model type has been set to
User-Supplied (using either the **ModelTypeStr** or **ModelTypeVal**
properties).

When this property is set, if the value of the property changes, the
ProgID will be extracted from the string and used to create the desired
user-supplied transformation object. Any such previously existing object
will be released. An **IGMUserSuppliedTransformation** interface pointer
will be obtained from the object, and all content of the
**UserSuppliedConfigurationParameters** string which follows the ProgID
definition will be used to set the **ConfigurationParameters** property
on the object's **IGMUserSuppliedTransformation** interface. Lastly, the
DatumTransformation's internal transformation graph will be updated
based upon the capabilities of the user-supplied object, as discovered
using its **IGMUserSuppliedTransformation::IsTransformationValid**
method.
