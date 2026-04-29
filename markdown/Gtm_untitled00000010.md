### GetActiveDate Method Example

Public Sub GTMExample()\
    Dim vDate As Variant\
On Error GoTo ExitSub\
\
        Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
        Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
        Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
        vDate = m_TransExt.**GetActiveDate()**\
\
        Debug.Print Format(vDate, \"MM/DD/YYYY\") & \" \" &
Format(vDate, \"HH:MM:SS AMPM\")\
\
        Set m_TransExt = Nothing\
        m_DB.Close\
        Set m_DB = Nothing\
\
        Exit Sub\
ExitSub:\
        MsgBox Err.Description\
End Sub\
\
