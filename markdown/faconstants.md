###### Constants {#t182686 .heading6}

A constant, also known as a literal or a scalar value, is a symbol that
represents a specific data value. The format of a constant depends on
the data type of the value it represents.

Constants are divided into the following categories:

  ------------------ -----------------
  Boolean            Decimal
  Character String   Geometry
  Currency           GUID
  DateTime           Integer Numeric
  ------------------ -----------------

**Constant identifiers**

A constant identifier represents the name stored in a type library.
Constant identifiers are most often used as arguments in functions.

Constant identifiers consist of as many as three parts, separated by
periods, as follows:

\[Constant.\]\[\<Enumeration Name\>.\]\<Constant Name\>

\<Constant Name\> is the base name of the constant and minimum required
for referencing any constant. It must be unique within its enumeration.
If the Constant Name is unique across all constants and fields, no
further scope qualification is required and the Constant Name alone is
sufficient.

\<Enumeration Name\> represents a group of related constants, which
usually form a domain. It precedes the Constant Name and is separated by
a period. It provides a scope identifier for Constant Name in the event
that the latter is not unique across all constant and fields.

The literal string "Constant", followed by a period, must precede the
Enumeration Name in the event that the Enumeration Name is in conflict
with a Group Name used with field identifiers.

Examples of constant identifiers are:

- Azimuth
- FormatType.Azimuth
- Constant.FormatType.Azimuth
- TrueMeas
- MeasType.TrueMeas
- Constant.MeasType.TrueMeas
- Meter
- Unit.Meter
- Constant.Unit.Meter

**Functional Attributes** has the following groups of related constant
identifiers that are used throughout the other functional expressions:
 FormatType, MeasType, Unit, and UnitType.

**Boolean constants**

**Boolean** constants are not defined. For this purpose use functions
TRUE() and FALSE().

**Character string constants**

**Character string** constants are enclosed in single quotation marks
and include alphanumeric characters (a-z, A-Z, and 0- 9) and special
characters, such as exclamation point (!), at sign (@), and number sign
(#).

Examples of character strings are:

\'Cincinnati\'

\'O\'\'Brien\'

\'Process X is 50% complete.\'

\'The level for job_id: %d should be between %d and %d.\'

\"O\'Brien\"

Empty strings are represented as two single quotation marks with nothing
in between.

**Currency constants**

Currency Constants are not supported.

**DateTime constants**

DateTime constants are not supported.  Instead of these constants, you
can use the DATE or TIME functions.

**Decimal constants**

**Decimal** constants are represented by a string of numbers that are
not enclosed in quotation marks and which do contain a decimal point.
Examples of **decimal** constants are:

1894.1204

2.0

101.5E5

0.5E-2

**Integer Numeric constants**

**Integer** constants are represented by a string of numbers that are
not enclosed in quotation marks and which do not contain decimal points.
**Integer** constants must be whole numbers; they cannot contain
decimals. Examples of **integer** constants are 1894 and 2.

**Geometry constants**

See the [Constants used in
Geometry](dp_constants_used_in_geometry_functions.htm "Constants used in Geometry Functions"){#h182687
.jumptemplate target="_self"} topic.

**GUID constants**

**GUID** constants are a string representing a globally unique
identifier (GUID) value. They can be specified in a character string
format. Example specifying GUID is:

{6F9619FF-8B86-D011-B42D-00C04FC964FF}

**Text function constants**

  ------------- --------------- ------------------------------------------------------------
  Enum Name     Constant Name   Description (Tooltip)
  TextLiteral   NewLine         Literal string containing a carriage return and line feed.
  ------------- --------------- ------------------------------------------------------------

**Specifying Negative and Positive Numbers**

To indicate whether a number is positive or negative, apply the + or -
unary operators to a numeric constant. This creates a numeric expression
that represents the signed numeric value. Numeric constants default to
positive if the + or - unary operators are not applied.

Signed **integer** expressions:

+145345234

-2147483648

Signed **decimal** expressions:

+145345234.2234

-2147483648.10

Signed **float** expressions:

+123E-3

-12E5

Signed **money** expressions:

-\$45.56

+\$423456.99

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Functions](183109.htm){target="_self"}                               |
|                                                                       |
| [Expression Functions](expression_functions.htm){target="_self"}      |
|                                                                       |
| [Data Types](fadata_types.htm){target="_self"}                        |
|                                                                       |
| [Identifiers](faidentifiers.htm){target="_self"}                      |
|                                                                       |
| [Operands](operands.htm){target="_self"}                              |
|                                                                       |
| [Operators](faoperators.htm){target="_self"}                          |
|                                                                       |
| [Operator Precedence](faoperator_precedence.htm){target="_self"}      |
|                                                                       |
| [Table of Operators](fatable_of_operators.htm){target="_self"}        |
|                                                                       |
| [Functions](fafunctions.htm){target="_self"}                          |
|                                                                       |
| [Expressions](dp_expressions.htm){target="_self"}                     |
|                                                                       |
| [Reserved Keywords](fareserved_keywords.htm){target="_self"}          |
|                                                                       |
| [Additional Examples](additional_examples.htm){target="_self"}        |
|                                                                       |
| [Expression Function                                                  |
| Packages](ExpressionFunctionPackagesNew_1.htm){target="_self"}        |
+-----------------------------------------------------------------------+
