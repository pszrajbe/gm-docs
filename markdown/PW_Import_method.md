# Import Method

### Description

The **Import** method imports the persistable properties of the
FeatureModel from the specified XML file to the specified database.

### Syntax

object.**Import**

### Elements

**object**

Required. The **AFMImportService** object.

### Return Type

Boolean

### Remarks

The **Database** and **InputFileName** properties must be set before
this method is invoked. The **InputFileName** must point to a valid,
readable XML file. If an error occurs, an exception is thrown. Refer to
the section below for a list of errors that can come directly from this
service. If a catastrophic error is encountered, the method returns
False. Otherwise, the method returns True (even when non-catastrophic
errors are encountered).

#### Error Handling

If the export does not succeed, see below for an explanation of the
error messages.

[Validation of Property Values]{.underline}

During import processing, the validation of the specified property
values is performed as outlined in the following table:

  ------------------- ------------------------------------------------------ ----------------------------------------------------------------------------
  **Property**        **Condition**                                          **Action**
  **Database**        Property is not set or the value is NULL.              Raise an exception and report the error: *Database property not set*.
  **InputFileName**   Property is not set or the value is an empty string.   Raise an exception and report the error: *InputFileName property not set*.
  ------------------- ------------------------------------------------------ ----------------------------------------------------------------------------

[Additional Exception Processing]{.underline}

During import processing, additional exception handling is performed as
described below. The following errors are catastrophic errors and the
import does not continue if any of these errors are encountered.

- If an error occurs while opening or reading a file (the input XML
  file, the *AFMRegisterObjectClass.ini* file,
  *AFMRegisterObjectType.ini* file, and so forth), an exception is
  raised. The following error is reported, followed by the underlying
  error from the operating system.\
  **Error encountered accessing \<filename\> file.\
  {Operating System Error}**
- If XML DOM cannot load the input XML file, an exception is raised. The
  following error is reported, followed by the error that is raised by
  the XML parser:\
  **Error encountered while reading input XML file.\
  {XML Parser Error}**
- If an invalid XML file version is encountered, an exception is raised
  and the following error is reported:\
  **Illegal or unsupported XML file version: \<version number\>.**
- If an error occurs while registering an object type, an exception is
  raised and the following error is reported:\
  **Error encountered while registering object type %s.**
- If an error occurs while registering an object class, an exception is
  raised and the following error is reported:\
  **Error encountered while registering object class %s.**

If a non-catastrophic error is encountered, a log file (*AFMImport.log*
in your temp folder) is created where the ProgID of the object that
failed to import is logged and the possible reasons for the error are
noted. If the log file exists, the information is appended to it. The
following are the most likely reasons for non-catastrophic errors:

- Persistable object is not an AFM object.
- Error creating persist instance of AFM object.

The following error is reported:

**Error encountered importing persistable properties of FeatureModel.
Possible reasons include AFM objects not registered on the system or the
AFMRegisterObjectClass.ini file does not contain entries for the AFM
objects. Please refer to log file '%s' for details.**
