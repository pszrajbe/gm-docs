### CreateRevisionSet Method Example

` Public Sub GTMExample()`\
`        Dim nRevSetId As Long`\
`        Dim validFromDate as Date`\
`        Dim validUntilMode as Long`\
`        Dim validUntilDate as Date`\
`        Dim isOptimistic as Boolean`\
`        Dim isRefreshed as Boolean`\
\
`On Error GoTo ExitSub`\
\
`                Set m_DB = CreateObject("OracleOLTTRW.GDatabase")`\
`                Call m_DB.OpenDatabase( "Oracle", , False, , "Scott/Tiger")`\
`                Set m_TransExt = m_DB.GetExtension("Transaction")`\
\
`                isOptimistic = True`\
`                isRefreshed = True`\
\
`                validFromDate = CDate("Jan 01, 2006")`\
\
`                validUntilMode = gtmValidUntilSpecifiedDate`\
`                validUntilDate = CDate("Jan 01, 2007")`\
\
`                nRevSetId = m_TransExt.CreateRevisionSet("RevisionSet1", _`\
`                 "Working on Roads", _`\
`                 "COWBOY/TAIKMAN",isOptimistic,isRefreshed,`\
`                 validFromDate,validUntilMode,validUntilDate)`\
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
\
\
