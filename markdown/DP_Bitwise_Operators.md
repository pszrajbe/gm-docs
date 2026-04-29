# Bitwise Operators

**Bitwise Operators** perform bit manipulations between two expressions
of any of the data types of the integer data type category (gdbByte,
gdbInteger, gdbLong).

  ----------------------------------- -----------------------------------
  **Operator\**                       **Meaning\**

  &\                                  Bitwise AND (two operands).\

  \|\                                 Bitwise OR (two operands).\

  \^\                                 Bitwise exclusive OR (two
                                      operands).\
  ----------------------------------- -----------------------------------

All bitwise operators perform an operation on one or more specified
integer values. For example, the \~ (Bitwise NOT) operator changes
binary 1s to 0s and 0s to 1s. To check bitwise operations, you can
convert or calculate decimal values.

For example, you want to add 150 and 75 together, but you're interested
in not only the decimal value of 225, but want to use binary arithmetic
(addition of 0s and 1s). Use the bitwise AND operator (&) for this
purpose.

If you are storing integer data (normal decimal values like the 150 and
75 mentioned earlier) and want to perform internal translation to do
binary math, use bitwise operators. Bitwise operators are also valuable
to get a NOT value which is not necessarily the exact opposite.
