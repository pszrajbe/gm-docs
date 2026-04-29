### GetRevisionSetParent Method Example

Public Sub GTMExample()\
     Dim sRevisionSet As String\
     Dim sRevisionSetParent As String\
\
On Error GoTo ExitSub\
\
     Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
     Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
     Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
     sRevisionSet = m_TransExt.GetActiveRevisionSet()\
     sRevisionSetParent = m_TransExt.GetRevisionSetParent( sRevisionSet
)\
\
     Set m_TransExt = Nothing\
     m_DB.Close\
     Set m_DB = Nothing\
\
     Exit Sub\
\
ExitSub:\
     MsgBox Err.Description\
End Sub\
\
