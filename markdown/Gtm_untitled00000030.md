### SetMultiRevisionSets Method Example

Public Sub GTMExample()\
    Dim szRevSetNames(10) As String\
On Error GoTo ExitSub\
\
        Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
        Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
        Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
        szRevSetNames(0) = \"2-Lane Roads\"\
        szRevSetNames(1) = \"4-Lane Roads\"\
        Call m_TransExt.**SetMultiRevisionSets**(szRevSetName, 2)\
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
