# GUID Property

### Description

The **GUID** property sets or gets a unique identifier for the
coordinate system. This identifier is a variant of type BSTR. It is a 38
byte ASCII representation of the GUID in the form
{12340001-4980-1920-6788-123456789012}.

### Syntax

object.**GUID**

### Elements

**object**

Required. The **CoordSystem** object.

### DataType

Read-write Variant

### Remarks

On input, if the given Variant is not of type BSTR standard OLE routines
will be used to attempt to convert it to BSTR type. If such conversion
is not possible an error is returned.

The BSTR value returned by this property may contain hexadecimal
characters. In that event the caller should make no assumptions
regarding the case. Either upper or lower case may be used on input and
neither should be assumed on output. The internal object storage is
binary rather than ascii.
