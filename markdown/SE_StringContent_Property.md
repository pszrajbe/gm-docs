# StringContent Property

### Description

The **StringContent** property is a string which specifies the actual
content of the text portion of the text point geometry. This string can
contain any of the following elements:

- *Field names from the input recordset* - These are specified using
  square brackets \[, \]. Thus, the parsing process will take text
  within brackets and attempt to substitute the field value for each
  record in the input recordset. If brackets are found to contain a
  non-existent field, the brackets and enclosing text will be parsed as
  constant text. Metadata attribute value formatting should be reflected
  when the attribute value is substituted in the final text point
  geometries (for example, settings such as precision, currency, and
  percentage should be honored)
- *Constant text* - This is specified by simply keying it in (without
  using square brackets).
- *New line characters* - These are specified by new line characters
  (carriage returns) within the string.

### Syntax

object.**StringContent**

### Elements

**object**

Required. The **GraphicsTextPipe** object.

### DataType

Read-Write String; can be Rich Text Format string.

### Remarks

Assume the **InputRecordSet** contained fields for CityName and
Population, and the user wanted the text point geometries for each city
feature in New Mexico to have the following look:

Albuquerque

Population = 753,000 persons

The **StringContent** property that would generate text point geometries
in this format would be:

"\[CityName\]\\nPopulation = \[Population\] persons"

Note that the presence of the separator in the number in the example is
determined by the display format specified in the metadata for that
field.

IMPORTANT: In the above example, the \"\\n\" also indicates a
placeholder for a Carriage Return (NewLine). The appropriate NewLine
syntax is dependent upon the programming language you are using. If you
are using Microsoft Active Server Pages (ASP), use the keyword vbNewLine
to indicate the NewLine.
