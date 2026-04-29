#### Calculator - VOID in Algebraic Expressions {#t367062 .heading4}

VOID is a special data value in Grid Analysis. It is considered as the
absence of data. VOID appears in an expression only when it is part of a
number list, such as in a relational expression.

### VOID Returns VOID {#void-returns-void .heading3}

In general, any expression performed on a cell with the value VOID
results in VOID. For example,

  ------------------ ----------
  *Expression*       *Result*
  1 + VOID           VOID
  SIN (VOID)         VOID
  MAX (VOID, 1, 3)   VOID
  ------------------ ----------

### A Few Occasions Where VOID is Handled Differently {#a-few-occasions-where-void-is-handled-differently .heading3}

+-----------------------------------+---------------------------------------------+
| 1\.                               | The relational comparison operators "=="    |
|                                   | (equal) and "!=" (not equal) can be used to |
|                                   | compare VOID cells to VOID cells. These     |
|                                   | operators will return either "1"            |
|                                   | (representing True) or "0" (representing    |
|                                   | False), but never VOID:                     |
|                                   |                                             |
|                                   |   ---------------- ----------               |
|                                   |   *Expression*     *Result*                 |
|                                   |   VOID == VOID     1                        |
|                                   |   VOID = *value*   0                        |
|                                   |   ---------------- ----------               |
|                                   |                                             |
|                                   |                                             |
|                                   |                                             |
|                                   | The other relational operators (\<, \<=,    |
|                                   | \>, \>=) will return VOID if the cell in    |
|                                   | one of the operand grid layers is VOID (for |
|                                   | example, newmap = (maplayer1 \>= VOID)).    |
|                                   | This is because relationship is calculated  |
|                                   | mathematically and VOID has no numerical    |
|                                   | value.                                      |
|                                   |                                             |
|                                   |   --------------------- ------------------- |
|                                   |   *Expression*          *Result*            |
|                                   |   VOID \> VOID          VOID                |
|                                   |   VOID \<= *value*      VOID                |
|                                   |   *value* \<= *value*   either "1" or "0"   |
|                                   |   --------------------- ------------------- |
|                                   |                                             |
|                                   |                                             |
+-----------------------------------+---------------------------------------------+
| 2\.                               | The Non-VOID (NV) functions AVGNV, MAXNV,   |
|                                   | and MINNV ignore VOID cells. These          |
|                                   | functions will only return VOID if all the  |
|                                   | operand cells being compared are VOID. In   |
|                                   | the case of the average function, AVGNV,    |
|                                   | VOID cells do not contribute to the count   |
|                                   | of values to average. The counterparts to   |
|                                   | these non-VOID functions are AVG, MAX, and  |
|                                   | MIN, and they will return VOID if VOID      |
|                                   | values appear in the expression.            |
|                                   |                                             |
|                                   |   -------------------- ----------           |
|                                   |   *Expression*         *Result*             |
|                                   |   AVGNV (VOID, 1, 3)   2                    |
|                                   |   MAXNV (VOID, 1, 3)   3                    |
|                                   |   MINNV (VOID, 1, 3)   1                    |
|                                   |   AVG (VOID, 1, 3)     VOID                 |
|                                   |   MAX (VOID, 1, 3)     VOID                 |
|                                   |   MIN (VOID, 1, 3)     VOID                 |
|                                   |   -------------------- ----------           |
|                                   |                                             |
|                                   |                                             |
+-----------------------------------+---------------------------------------------+

### Expressions Not Containing VOID That Result in VOID {#expressions-not-containing-void-that-result-in-void .heading3}

Expressions that do not contain VOID may result in VOID if:

1.  there is a floating-point overflow or underflow (that is, the number
    exceeds 1.0E38 or is less than 1.0E-38)
2.  the result of the expression is undefined (for example, division by
    0, TAN(p/2), Log(-1))
