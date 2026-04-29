### GetMultiRevisionSets Method Example

Public Sub GTMExample()\
    Dim szRevSets As Variant\
    Dim i As Long\
On Error GoTo ExitSub\
\
        Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
        Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
        Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
        SzRevSets = m_TransExt.**GetMultiRevisionSets**\
  \
        For i = LBound(szRevSets) To UBound(szRevSets)\
                Debug.Print i & \" \" & szRevSets(i)\
        Next i\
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
