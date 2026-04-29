### GetValidTime Method Example

` Public Sub GTMExample()`\
\
`Dim vFromDate As Variant`\
`Dim untilMode As Long`\
`Dim vUntilDate As Variant`\
\
`        On Error GoTo ExitSub`\
\
`        Set m_DB = CreateObject("OracleOLTTRW.GDatabase")`\
`        Call m_DB.OpenDatabase( "Oracle", , False, , "Scott/Tiger")`\
`        Set m_TransExt = m_DB.GetExtension("Transaction")`\
\
`          m_TransExt.GetValidTime vFromDate, untilMode, vUntilDate`\
\
`          Debug.Print Format(vFromDate, "MM/DD/YYYY") & " " & Format(vFromDate,`\
`                 "HH:MM:SS AMPM")`\
\
`            If (untilMode = gtmValidUntilSpecifiedDate) then`\
`                 Debug.Print Format(vUntilDate, "MM/DD/YYYY") & " " & Format(vUntilDate,`\
`                 "HH:MM:SS AMPM")`\
`            End if`\
\
`            Set m_TransExt = Nothing`\
`            m_DB.Close`\
`            Set m_DB = Nothing`\
\
`            Exit Sub`\
`ExitSub:`\
`            MsgBox Err.Description`\
`End Sub`\
\
\
\
