# LiteralConversion

The **LiteralConversion** interface is implemented by the
**LiteralConversion** extensions: **DefaultValueLiteralConversion** and
**SQLLiteralConversion** that provide a means to translate between data
values of well-known types / formats and the equivalent string
constants.

**Typelib:** LiteralConversionExtension  **ProgID:** n/a

+:-----------------------+:---------------+
| Methods:               |                |
+------------------------+----------------+
| ConvertFromLiteral     | \[in\] BSTR    |
|                        | LiteralString\ |
|                        | \[out\]        |
|                        | Variant\*      |
|                        | DataValue\     |
|                        | \[out,retval\] |
|                        | S_OK           |
|                        | ReturnValue    |
+------------------------+----------------+
| ConvertToLiteral       | \[in\] Variant |
|                        | DataValue\     |
|                        | \[out\] BSTR\* |
|                        | LiteralString\ |
|                        | \[out,retval\] |
|                        | S_OK           |
|                        | ReturnValue    |
+------------------------+----------------+
