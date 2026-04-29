#### Mixed Mode Arithmetic {#t367058 .heading4}

Grid Analysis follows standard mixed mode arithmetic logic when operands
of different data types appear in an algebraic expression. When
[fixed-point](glossary.htm#o368992 "Fixed-Point Number"){#h369053
.jumptemplate target="_self"} and
[floating-point](glossary.htm#o368993 "Floating-Point Number"){#h369054
.jumptemplate target="_self"} data type grid layers are mixed, the data
type of the resultant grid layer depends on the order of the grid
layers, and the operators and functions used.

### Using All Fixed-Point Data Operands {#using-all-fixed-point-data-operands .heading3}

If a given operator or function is given all fixed-point values, the
result will have fixed-point values.

### Using a Floating-Point Operand {#using-a-floating-point-operand .heading3}

If any operand of an operator or function is a floating-point value,
then all operands are changed to floating-point data and the result has
a floating-point value.

The following are exceptions to the rule:

1.  all trigonometric and logarithmic functions return floating-point
    data
2.  the PREC and FLOAT functions return floating-point data
3.  the TRUNC and COUNT functions return fixed-point data
4.  the relational operators (\<, \<=, \>, \>=, ==, !=) and the logical
    operators (AND, OR, NOT, &, \|, !) return fixed-point results (1 or
    0, where 1 = True and 0 = False)

### Constants {#constants .heading3}

Constants in an expression are considered fixed-point unless they
contain a decimal point.

### Using Brackets to Control Mixed Mode Arithmetic {#using-brackets-to-control-mixed-mode-arithmetic .heading3}

The extent of mixed mode arithmetic is bound by brackets. For example,

  ----- -------------------- -----------------
        Example              Result
  1\.   (3/4) + 5.0          5.0, *not 5.75*
  2\.   FLOAT(3/4) + 5.0     5.0, *not 5.75*
  3\.   (3./4) + 5.0         5.75
  4\.   (FLOAT(3)/4) + 5.0   5.75
  ----- -------------------- -----------------

In the first example, (3/4) + 5.0, "(3/4)" is not promoted to
floating-point arithmetic because of the brackets. No decimal places are
allowed in fixed-point arithmetic; therefore, 3 divided by 4 equals
zero.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} Fixed-point math always truncates
the result.

In the second example, FLOAT(3/4) + 5.0, the function FLOAT does not
convert 3 divided by 4 into a floating-point number, because, by order
of operations, 3 divided by 4 is performed first. FLOAT (0) equals zero.
Again, the brackets bound the rules of mixed mode arithmetic.

In the third example, (3./4) + 5.0, mixed mode arithmetic is performed.
The 4 is promoted to the floating-point number 4.0 because a
floating-point value occurs within the brackets.

In the final example, (FLOAT(3)/4) + 5.0, the order of operations makes
the FLOAT (3) operation occur before dividing the 3 by 4; therefore,
this operation is equivalent to the third example.

Algebraic statements may contain up to 50 levels of bracketing.
Expressions may be embedded in functions, as in most programming
languages.
