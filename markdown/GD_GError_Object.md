# GError Object

### Description

A **GError** object contains details about GDO data access errors. Any
operation involving GDO access objects can generate one or more errors.
As each error occurs, one or more **GError** objects are added to the
**GErrors** collection. Information about each error can be retrieved
through the properties of the **GError** object. This information
includes the following:

- A textual description of the error
- The help context identifier and help file name for the applicable
  error help topic
- The number of the most recent error
- The name of the object class on which the error occurred

### Remarks
