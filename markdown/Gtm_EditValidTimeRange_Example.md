### EditValidTimeRange Method Example

` Public Sub GTMExample()`\
\
`        Dim validFromDate as Date`\
`        Dim validUntilMode as Long`\
`        Dim validUntilDate as Date`\
\
`On Error GoTo ExitSub`\
\
`                Set m_DB = CreateObject("OracleOLTTRW.GDatabase")`\
`                Call m_DB.OpenDatabase( "Oracle", , False, , "Scott/Tiger")`\
`                Set m_TransExt = m_DB.GetExtension("Transaction")`\
\
\
`                validFromDate = CDate("Jan 01, 2006")`\
\
`                validUntilMode = gtmValidUntilSpecifiedDate`\
`                validUntilDate = CDate("Jan 01, 2007")`\
\
`                Call m_TransExt.EditValidTimeRange("RevSet1","Schema1.Table1","1,2,3", 3,validFromDate,`\
`                 validUntilMode,validUntilDate )`\
\
`                Set m_TransExt = Nothing`\
`                m_DB.Close`\
`                Set m_DB = Nothing`\
\
`                Exit Sub`\
`ExitSub:`\
`                MsgBox Err.Description`\
`End Sub`\
\
