# Observations Property

### Description

The **Observations** property returns the **Observations** collection
object contained within the **LeastSquares** object. The member
**Observation** objects contain the control or check point pairs and
statistics which are kept per-observation.

### Syntax

object.**Observations**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only **Observations** Object

### Remarks

Although the **LeastSquares.Observations** property is read-only (a
particular **Observations** collection cannot be assigned via a property
set), the **Observations** collection itself is modifiable, using its
methods such as **Add** or **Delete**.
