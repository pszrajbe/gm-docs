# Convert Method

### Description

The **Convert** method converts the standard GeoMedia warehouse to
warehouse with Advanced Feature Model.

### Syntax

object.**Convert**

### Elements

**object**

Required. The **AFMConvertService** object.

### Return Type

NULL

### Remarks

The **Connection** property must be set before this method is invoked.
If an error occurs, an exception is thrown. Refer to the section below
for a list of errors that can come directly from this service.

#### Error Handling

If the convert does not succeed, see below for an explanation of the
error messages.

During convert processing, exception handling is performed as described
below. The following errors are catastrophic errors and the import does
not continue if any of these errors are encountered.

- If an error occurs while opening or reading a file (the
  *AFMRegisterObjectClass.ini* file, *AFMRegisterObjectType.ini* file,
  and so forth), an exception is raised. The following error is
  reported, followed by the underlying error from the operating system.\
  **Error encountered accessing \<filename\> file.\
  {Operating System Error}**
- If an error occurs while registering an object type, an exception is
  raised and the following error is reported:\
  **Error encountered while registering object type %s.**
- If an error occurs while registering an object class, an exception is
  raised and the following error is reported:\
  **Error encountered while registering object class %s.**
