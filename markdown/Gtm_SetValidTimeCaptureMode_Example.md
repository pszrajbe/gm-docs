### SetValidTimeCaptureMode Method Example

` Public Sub GTMExample()`\
\
`Dim validTimeCaptureMode As Long`\
\
`        On Error GoTo ExitSub`\
\
`        Set m_DB = CreateObject("OracleOLTTRW.GDatabase")`\
`        Call m_DB.OpenDatabase( "Oracle", , False, , "Scott/Tiger")`\
`        Set m_TransExt = m_DB.GetExtension("Transaction")`\
\
`        validTimeCaptureMode = gtmCaptureForAllModifications`\
`        m_TransExt.SetValidTimeCaptureMode validTimeCaptureMode`\
\
`          Set m_TransExt = Nothing`\
`          m_DB.Close`\
`          Set m_DB = Nothing`\
\
`          Exit Sub`\
`ExitSub:`\
`            MsgBox Err.Description`\
`End Sub`\
\
