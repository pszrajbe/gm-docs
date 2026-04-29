### Refresh Method Example

Public Sub GTMExample()\
On Error GoTo ExitSub\
\
                Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
                Call m_DB.OpenDatabase( \"Oracle\", , False, ,
\"Scott/Tiger\")\
                Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
                Call m_TransExt.**Refresh**(\"RevSet1")\
\
                Set m_TransExt = Nothing\
                m_DB.Close\
                Set m_DB = Nothing\
\
                Exit Sub\
ExitSub:\
                MsgBox Err.Description\
End Sub\
