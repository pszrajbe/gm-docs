# Implementing Aggregation Functions

The following implementation rules should be followed when creating
aggregation functions and their properties and methods.

**IsMultipleValues**

This property is always False.

` Result = False`\

**EOF**

Since the **IsMultipleValues** property is False, this method is never
invoked.

**MoveNext**

Since the **IsMultipleValues** property is False, this method is never
invoked.

**Value**

Since this kind of function typically takes a long time to execute, this
property will evaluate the result only one time, when **Value** is
invoked the first time, until the **Reset** method is called.

` if not m_AlreadyEvaluated then`\
`  m_Value = ???     ‘ Evaluation of the aggregation function`\
`  m_AlreadyEvaluated = True`\
`End if`\
`Result = m_Value`\

**Reset**

The method **Reset** clears cache variables.

` For each P in FunctionParameters`\
`  P.Reset`\
`next P`\
`m_AlreadyEvaluated = False`\

**Validate**

The method **Validate** validates input parameters and their count, and
the **Type**, **SubType**, and **IsMultipleValues** properties.

For example, with the function AVG(param), the parameter must be
multiple in nature, but in the SampleFunctions is implemented the
function Sample.MAX that has at least one parameter and each parameter
can be single or multiple.

**Close**

The purpose of the **Close** method is to release services that are held
by the function package. The best example is topological functions like
MERGE which release the TopologyService.
