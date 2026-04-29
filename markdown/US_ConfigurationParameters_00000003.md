# ConfigurationParameters Property

### Description

The **ConfigurationParameters** property specifies the parameters which
are required to configure the user-supplied transformation object.

The string assigned to this property will be an alpha-numeric character
string that consists of a semicolon-delimited sequence of name-value
pairs in the form of "name=value;". The number of semicolon-delimited
name-value pairs used is determined by the specific implementation of
the user-supplied transformation object, and using none is permissible.
A user-supplied transformation object should expect that the property
will be set prior to calls to either of the interface's methods, and
once this property is set, the implementing object should configure
itself to be ready for the invocation of the methods.

### Syntax

object.**ConfigurationParameters**

### Elements

object

Required. The **IGMUserSuppliedTransformation** interface.

### DataType

Read-write String

### Remarks
