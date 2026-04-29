# CompositeText Property

### Description

The **CompositeText** property specifies whether the text is a composite
or a generic collection. The behavior of a composite collection is
defined in the Remarks.

### Syntax

object.**CompositeText**

### Elements

**object**

Required. The **TextPointGeometry** object.

### DataType

Read-write Boolean

### Remarks

The property designation is on the individual components of a geometry
collection object. It is not designated on the collection object itself.
The option may be set only if the geometry is part of a Collection
Geometry that contains an ordered set of single-character or
zero-character **TextPointGeometry** members exclusively. All members
must have the same setting for this option. If set, it indicates that,
whenever necessary or appropriate (for example, for the purpose of
editing the string), the characters of the individual members are to be
concatenated and treated as a single word or phrase rather than as
logically independent and distinct text strings.
