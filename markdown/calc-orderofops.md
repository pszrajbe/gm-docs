#### Calculator - Order of Operations {#t367060 .heading4}

Grid Analysis follows uses standard order of operation logic.

Expressions are evaluated in the following order:

  ------- ------------------ --------------------------------------------------------------------------
  Order   Symbol(s)          Name(s)
  1\.     ( )                Brackets
  2\.     -, !, NOT          Negation, NOT, NOT
  3\.     \^                 Power/Exponent
  4\.     \*, /, %           Multiplication, Division, Modulus
  5\.     +, -               Addition, Subtraction
  6\.     \<, \<=, \>, \>=   Less than, Less than or equal to, Greater than, Greater than or equal to
  7\.     ==, !=             Equal to, Not equal to
  8\.     AND, &             Boolean "And", Boolean "And"
  9\.     OR, \|             Boolean "Or", Boolean "Or"
  ------- ------------------ --------------------------------------------------------------------------

Operations at the same level are performed from left to right.

### Examples {#examples .heading3}

The following examples illustrate how the order of operation rules are
applied.

Evaluate: **\"Layer A\" + \"Layer B\" - \"Layer C\" \* \"Layer D\" \^
2**

1.  Raise to the second power each cell value of Layer D.
2.  Cell by cell, multiply the values of Layer C times the the results
    of step 1.
3.  Cell by cell, add the values of Layers A and B.
4.  Cell by cell, subtract the product of step 2 from the sum of step 3.

Evaluate: **(\"Layer A\" + \"Layer B\" - \"Layer C\") \* \"Layer D\" \^
2**

1.  Cell by cell, add the values of Layers A and B.
2.  Cell by cell, subtract the values of Layer C from the result of step
    1.
3.  Raise to the second power each cell value of Layer D.
4.  Cell by cell, multiply the results of steps 2 and 3.

Evaluate: **(\"Layer A\" + \"Layer B\" - \"Layer C\" \* \"Layer D\") \^
2**

1.  Cell by cell, multiply the values of Layer C times the values of
    Layer D.
2.  Cell by cell, add the values of Layers A and B.
3.  Cell by cell, subtract the results of step 1 from the results of
    step 2.
4.  Raise to the second power each cell value of the results of step 3.
