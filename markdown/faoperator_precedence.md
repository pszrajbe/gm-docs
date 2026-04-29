###### Operator Precedence {#t183055 .heading6}

When a complex expression has multiple operators, operator precedence
determines the sequence in which the operations are performed. The order
of execution can significantly affect the resulting value.

An operator on higher levels is evaluated before an operator on a lower
level.  Operators have the following precedence levels.

- \+ (Positive), - (Negative), \~ (Bitwise NOT)
- \* (Multiply), / (Division), % (Modulo)
- \+ (Add), (+ Concatenate), - (Subtract)
- =,  \>,  \<,  \>=,  \<=,  \<\>, != (Comparison operators)
- \^ (Bitwise Exlusive OR), & (Bitwise AND), \| (Bitwise OR)
- IS NULL, IS NOT NULL, BETWEEN, NOT BETWEEN, IN, NOT IN, LIKE, NOT LIKE
- NOT
- AND
- OR, XOR

When two operators in an expression have the same operator precedence
level, they are evaluated left to right based on their position in the
expression.

Use parentheses to override the defined precedence of the operators in
an expression. Everything within the parentheses is evaluated first to
yield a single value before any operator outside of the parentheses can
use that value.

If an expression has nested parentheses, the most deeply nested
expression is evaluated first.  The following example contains nested
parentheses, with the expression 5 - 3 in the most deeply nested set of
parentheses:

2\*(4+(5-3))

This expression yields a value of 2.  Then, the addition operator (+)
adds this result to 4, which yields a value of 6.  Finally, the 6 is
multiplied by 2 to yield an expression result of 12.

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
| [Table of Operators](fatable_of_operators.htm){target="_self"}        |
|                                                                       |
| [Functions](fafunctions.htm){target="_self"}                          |
|                                                                       |
| [Constants](faconstants.htm){target="_self"}                          |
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
