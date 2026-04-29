# SingleParameterConstraint Object

### Description

The **SingleParameterConstraint** object allows the constraint of one of
the transformation parameters such that the parameter must have a
specified value.

Properties for the **SingleParameterConstraint** object define the
following information:

- The index within the transformation parameters array (of the owning
  **LeastSquares** object) which identifies the particular parameter to
  be constrained.
- The value to which the parameter is constrained.

### Remarks

At this time the Automation model does not allow constraints which
involve more than one parameter (e.g. \"Parameter 1 must equal twice
Parameter 4\").

The **TransformationParameterIndex** property of a
**SingleParameterConstraint** must be greater than or equal to zero and
less than the **LeastSquares.NumberTransformationParameters** property.
