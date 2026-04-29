# AddressDefinitions Property

### Description

The **AddressDefinitions** property is provided to expose a full list of
all address definitions that can be used as input when using this
**GeocodingDirectory**.

### Syntax

object.**AddressDefinitions**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

### DataType

Read-Only **GMCollection** of **AddressDefinition** objects

### Remarks

The **LoadDirectory** method must be called before this method is
invoked; otherwise, a trappable error is raised.
