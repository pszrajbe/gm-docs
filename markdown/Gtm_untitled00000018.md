### GetSecuredTables Method Example

Public Sub GTMExample()\
    Dim szTables As Variant\
    Dim i As Long\
On Error GoTo ExitSub\
\
        Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
        Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
        Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
        SzTables = m_TransExt.**GetSecuredTables**\
  \
        For i = LBound(szTables) To UBound(szTables)\
                Debug.Print i & \" \" & szTable(i)\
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
