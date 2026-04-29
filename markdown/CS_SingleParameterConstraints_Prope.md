# SingleParameterConstraints Property

### Description

The **SingleParameterConstraints** property returns the
**SingleParameterConstraints** collection object contained within the
**LeastSquares** object. The member **SingleParameterConstraint**
objects define constraints upon individual parameters of the
transformation.

### Syntax

object.**SingleParameterConstraints**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only **SingleParameterConstraints** Object

### Remarks

Although the **LeastSquares.SingleParameterConstraints** property is
read-only (a particular **SingleParameterConstraints** collection cannot
be assigned via a property set), the **SingleParameterConstraints**
collection itself is modifiable, using its methods such as **Add** or
**Delete**.
