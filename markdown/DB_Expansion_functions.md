# Implementing Expansion Functions

The following implementation rules should be followed when creating
expansion functions and their properties and methods.

This kind of function should implement an output buffer that will
contain results, and which the system can iterate over using **EOF**,
**MoveNext** and **Value**. The function can be implemented in such a
way that the values will be evaluated on demand, taking less memory, but
it is not possible in all cases without a big impact to performance. The
following sections describe an expansion function using a buffer and an
index-based iterator.

**IsMultipleValues**

This property is always True.

**EOF**

Returns True when the position is after the last value of the output
buffer.

` If not m_AlreadyEvaluated Then`\
`  EvaluateResults into m_Output array`\
`  m_OutputIndex = 0`\
`  m_AlreadyEvaluated = True`\
`End If`\
`Result = m_OutputIndex >= m_Output.Count`\

**MoveNext**

Moves the iterator position in the output buffer to the next item. If
the position is after the last item, the method fails.

` if m_OutputIndex >= m_Output.Count then`\
`  Err.Raise …`\
`end if`\
`m_OutputIndex = m_OutputIndex+1`\

**Reset**

` For each P in FunctionParameters`\
`  P.Reset`\
`Next P`\
`m_AlreadyEvaluated = False`\

**Value**

Since this kind of function typically takes a long time to execute, this
property will evaluate the result only one time, when the **Value** is
invoked first time, until the **Reset** method is called.

` if m_OutputIndex >= m_Output.Count then`\
`  Err.Raise …`\
`end if`\
`Result = m_Output(m_OutputIndex)`\
