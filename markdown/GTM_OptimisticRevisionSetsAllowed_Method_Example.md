### OptimisticRevisionSetsAllowed Method Example

Public Sub GTMExample()\
\
On Error GoTo ExitSub\
\
                Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
                Call m_DB.OpenDatabase( \"Oracle\", , False, ,
\"Scott/Tiger\")\
                Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
                If( m_TransExt.**OptimisticRevisionSetsAllowed** = True
) Then\
                 MsgBox \"Optimistic revision sets allowed.\"\
                Else\
                 MsgBox \"Optimistic revision sets are not allowed. \"\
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
