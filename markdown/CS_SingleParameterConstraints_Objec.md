# SingleParameterConstraints Object

### Description

The **SingleParameterConstraints** collection object holds all of the
constraints which have been defined on the owning **LeastSquares**
object's transformation parameters.

Methods for the **SingleParameterConstraints** object provide the
following capabilities:

- Add a **SingleParameterConstraint** to the collection.
- Delete a specified **SingleParameterConstraint** from the collection.
  The **SingleParameterConstraint** is specified by its index number
  within the collection.
- Delete all **SingleParameterConstraint** objects from the collection.
- Return a specified **SingleParameterConstraint** from the collection.
  The **SingleParameterConstraint** is specified by its index number
  within the collection.

Read-only properties for the **SingleParameterConstraints** object
contain the following information:

- The count of all **SingleParameterConstraint** objects in the
  collection.

### Remarks

The **SingleParameterConstraints** collection may not have a **Count**
greater than or equal to the **NumberTransformationParameters** of the
owning **LeastSquares** object.
