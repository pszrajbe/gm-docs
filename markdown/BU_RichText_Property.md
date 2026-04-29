# RichText Property

### Description

The **RichText** property sets or gets the rich-text string for the
geometry object. Note that this string must be in rich-text format.

### Syntax

object.**RichText**

### Elements

**object**

Required. The **TextPointGeometry** object.

### DataType

Read-write String

### Remarks

The value of the **RichText** property is always read and written in
Unicode format. When set, the **Format** property subsequently has a
value of *gmfRichText*. The value is converted into a single-byte 7-bit
ANSI representation of the string for internal storage purposes.

When read, the behavior is as follows according to the current value of
the **Format** property (that is, according to the format of text
currently stored):

- If the **Format** property is *gmfRichText* -- the rich text string is
  returned. The internal single-byte 7-bit ANSI representation is
  converted to Unicode.
- If the **Format** property is *gmfUnformatted* -- the multi-byte
  representation is converted to rich text format using the language of
  the current local code page.
- If the **Format** property is *gmfUnicode* -- the Unicode
  representation is converted to rich text based on RTF specification
  1.6.
