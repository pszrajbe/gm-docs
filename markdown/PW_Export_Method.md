# Export Method

### Description

The **Export** method exports the persistable properties of the
database's FeatureModel to the specified XML file.

### Syntax

object.**Export**

### Elements

**object**

Required. The **AFMExportService** object.

### Return Type

Boolean

### Remarks

The **Database** and **OutputFileName** properties must be set before
this method is invoked. The FeatureModel must exist in the database and
be valid. The **OutputFileName** must point to a valid, writable XML
file. If the export succeeds, the value of True is returned; otherwise,
the method returns False. See the section below for error handling.

#### Error Handling

If the export does not succeed, see the table below for an explanation
of the error messages.

[Validation of Property Values]{.underline}

During export processing, the validation of the specified property
values is performed as described in the following table.

  -------------------- ------------------------------------------------------------------- ----------------------------------------------------------------------------------------
  **Property**         **Condition**                                                       **Action**
  **Database**         Property is not set or the value is NULL.                           Raise an exception and report the error: *Database property not set*.
  **Database**         FeatureModel does not exist in the database.                        Raise an exception and report the error: *Error accessing FeatureModel from Database*.
  **OutputFileName**   Property is not set or the value is an empty string.                Raise an exception and report the error: *OutputFileName property not set*.
  **FeatureClasses**   One of the strings does not match an existing feature class name.   Raise an exception and report the error: *Invalid Feature Class name: %s*.
  -------------------- ------------------------------------------------------------------- ----------------------------------------------------------------------------------------

[Additional Exception Processing]{.underline}

During export processing, additional exception handling is performed as
follows:

If an error occurs while opening or writing to the output file, an
exception is raised, and the underlying error from the operating system
is reported.
