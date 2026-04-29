# Implementing Cluster Functions

The following implementation rules should be followed when creating
cluster functions and their properties and methods.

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
`m_AlreadyEvaluated = True`\

**Value**

Since this kind of function typically takes a long time to execute, this
property will evaluate the result only one time, when the **Value** is
invoked first time, until the **Reset** method is called.

` if m_OutputIndex >= m_Output.Count then`\
`  Err.Raise …`\
`end if`\
`Result = m_Output(m_OutputIndex)`\
