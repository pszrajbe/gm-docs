# Format Property

### Description

The **Format** property specifies whether the text string stored in the
**TextPointGeometry** object is in unformatted multi-byte format, in
rich-text format, or in Unicode format.

Select the **Constants** button above for a list of constant values and
names.

**Note**: The default value for this property is *gmfUnformatted* (1).

### Syntax

object.**Format**

### Elements

**object**

Required. The **TextPointGeometry** object.

### DataType

Read-only Integer

### Remarks

The value of the **Format** property reflects the internal storage of
the text string. The string values that are read and written using the
**RichText** and **Text** properties are always in Unicode.
