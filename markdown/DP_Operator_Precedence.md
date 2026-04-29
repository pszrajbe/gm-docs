# Operator Precedence

When a complex expression has multiple operators, operator precedence
determines the sequence in which the operations are performed. The order
of execution can significantly affect the resulting value.

Operators have these precedence levels. An operator on higher levels is
evaluated before an operator on a lower level:

- \+ (Positive), - (Negative), \~ (Bitwise NOT)
- (Multiply), / (Division), % (Modulo)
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
expression is evaluated first. This example contains nested parentheses,
with the expression 5 - 3 in the most deeply nested set of parentheses.
This expression yields a value of 2. Then, the addition operator (+)
adds this result to 4, which yields a value of 6. Finally, the 6 is
multiplied by 2 to yield an expression result of 12.

2\*(4+(5-3))
