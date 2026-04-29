# GeocodingDirectory Property

### Description

The **GeocodingDirectory** property specifies the XML that conforms to
the **GeocodingDirectory** XML schema.

### Syntax

object.**GeocodingDirectory**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

This property is required. The **GeocodingDirectory** must be a valid
XML document that conforms to the **GeocodingDirectory** XML schema. If
it is not, a trappable error will be thrown during processing.

The contents of this XML document are read by the pipe and are used to
instantiate the underlying geocoding engines in the appropriate manner,
using the appropriate geocoding dataset. The contents are also exposed
from the pipe via the **GeocodingDirectoryService** property. This
permits you to determine the address definition required for the
geocoding dataset.

The pipe ignores any error that might occur while loading the specified
geocoding dataset (due to reasons such as a missing *AGI* file). This is
done by handling the **ErrorOccurred** event raised by the
**GeocodingDirectoryService** \-- the pipe sets the *bContinue* argument
of the event to True.
