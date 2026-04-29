### IsTableSecure Method Example

Public Sub GTMExample()\
\
On Error GoTo ExitSub\
\
        Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
        Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
        Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
        If( m_TransExt.**IsTableSecure**(\"2-Lane Roads\") = True )
Then\
                MsgBox \"Table Roads is secured.\"\
        Else\
                MsgBox \"Table Roads is NOT secured. \"\
        End If\
\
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
\
