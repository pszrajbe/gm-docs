# CompatibilityStatus Property

### Description

The **CompatibilityStatus** property returns a value that indicates
whether the version of the object instance (as identified by the
**Moniker** property) in the library is available for load and/or
update.

### Syntax

object.**CompatibilityStatus**

### Elements

**object**

Required. The **LibraryFolder** object.

### DataType

Read-Only Long

### Remarks

Valid values for **CompatibilityStatus** are:

- *gmlObjectIncompatible* (0x0) - Indicates that the object instance in
  the library is neither loadable nor updatable. This value is set if
  the object instance satisfies **any of** the following conditions:
  - The object instance stored in the library is unknown to the
    installed software.
  - The version of the object instance stored in the library is greater
    than the version supported by the installed software.
  - The object instance stored in the library has a \"Required\"
    relationship with a referenced object instance at any depth, and the
    referenced object instance is *gmlObjectIncompatible*.

<!-- -->

- *gmlObjectCompatible* (0x01) - Indicates that the object instance in
  the library is both loadable and updatable. This value is set if the
  object instance satisfies **all of** the following conditions:
  - The version of the object instance stored in the library is the same
    as the version supported by the installed software.
  - There is no case in which the object instance stored in the library
    has a \"Required\" relationship with a referenced object instance at
    any depth, and the referenced object instance is something other
    than *gmlObjectCompatible*.

<!-- -->

- *gmlObjectCompatibleBackward* (0x02) - Indicates that the object
  instance in the library is both loadable and updatable, but that an
  update will cause a version upgrade of the object within the library.
  This value is set if the object instance satisfies **any of** the
  following conditions:
  - The version of the object instance stored in the library is less
    than the version supported by the installed software.
  - The object instance stored in the library has at least one
    referenced object instance with *gmlObjectCompatibleBackward*.

<!-- -->

- *gmlObjectIncomplete* (0x04) - Indicates that the object instance in
  the library is both loadable and updatable, but that one or more
  referenced objects cannot be loaded or updated. This value is set when
  it satisfies **all of** the following conditions:
  - The version of the object instance stored in the library conforms to
    the rules of *gmlObjectCompatible*.
  - The object instance stored in the library has a \"Member\" or
    \"Optional\" relationship with a referenced object instance at any
    depth, and the referenced object instance is
    *gmlObjectIncompatible*.

<!-- -->

- *gmlObjectIncompleteBackward* (0x08) - Indicates that the object
  instance in the library is both loadable and updatable, but that one
  or more referenced objects cannot be loaded or updated, and that an
  update will cause a version upgrade of the object within the library.
  This value is set when it satisfies **all of** the following cases:
  - The version of the object instance stored in the library conforms to
    the rules of *gmlObjectCompatibleBackward*.
  - The object instance stored in the library has a \"Member\" or
    \"Optional\" relationship with a referenced object instance at any
    depth, and the referenced object instance is
    *gmlObjectIncompatible*.

Object instances having **CompatibilityStatus** other than
*gmlObjectIncompatible* are both loadable and updatable. However, any
attempt to overwrite the library-resident object overwrites its content
(including loss of members for incomplete statuses) and upgrades its
version.
