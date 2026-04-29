# ProjectionToPaperMatrix Property

### Description

The **ProjectionToPaperMatrix** property sets or gets the transformation
matrix between the projection and paper reference spaces. The 4 x 4
matrix consists of an array of 16 Double values arranged in column-major
order.

### Syntax

object.**ProjectionToPaperMatrix**

### Elements

object

Required. The **PaperSpace** object.

### DataType

Read-write Variant

### Remarks

The nominal map scale is contained within the projection-to-paper
matrix. This property's array implementation is an exception to OLE
Automation rules that can cause problems in certain cases for Automation
programming hosts. In VB, for example, if a **PaperSpace** object is
strong-typed ("Dim VariableName As PaperSpace"), then an attempt to
access the **ProjectionToPaperMatrix** property with this variable will
not compile. This can be worked around in VB by declaring the variable
"As Object" (weak-typed) or by using a temporary weak-typed variable.

The default matrix is a scale matrix which contains 0.00002 in the
diagonal scale elements for x, y, and z (this reflects the default
**NominalMapScaleDenominator** of 50,000).
