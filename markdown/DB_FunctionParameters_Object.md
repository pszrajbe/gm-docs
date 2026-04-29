# FunctionParameters Object

### Description

When an expression is passed into the **FunctionalAttribute** object,
this object parses the expression and builds an expression tree. The
expression tree contains functions, constants, field references, and
simple operators such as addition and multiplication. Since most
functions have parameters, the **FunctionParameter** object is used for
encapsulating these heterogeneous sub-expressions.

How are the **FunctionParameter** objects passed to the function? These
objects are passed as one object that holds multiple objects, through
the **FunctionParameters** collection.
