### SetActiveRevisionSet Method Example

Public Sub GTMExample()\
\
On Error GoTo ExitSub\
\
        Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
        Call m_DB.OpenDatabase( \"Oracle\", , False, , \"Scott/Tiger\")\
        Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
        Call m_TransExt.**SetActiveRevisionSet**(\"RevisionSet1\" )\
\
        Set m_TransExt = Nothing\
        m_DB.Close\
        Set m_DB = Nothing\
\
        Exit Sub\
ExitSub:\
        MsgBox Err.Description\
End Sub\

**Note:** If you have developed your own Revision Sets Dialog to use
instead of the default one provided with GeoMedia Professional, you need
to do the following in order to see the changes on your dialog when
making RevisionSet changes through your code.

After you set the active revision set using the **SetActiveRevisionSet**
method, you need to reload the database (use the **ReloadDatabase**
method on the **Connection** object) and then reload the LegendEntries.

Sample code:

` Dim i As Long`\
`Set Connections = document.Connections`\
`For i = 1 To Connections.Count`\
`    Set Connection = Connections.Item(i)`\
`    Connection.ReloadDatabase`\
`    Set Connection = Nothing`\
`Next`\
\
\
`Dim Legend As Legend`\
`Dim LegendEntries As LegendEntries`\
`Dim LegendEntry As LegendEntry`\
\
\
`Set Legend = document.Windows(i).MapView.Legend ' Or Application.ActiveWindow.MapView.Legend`\
`Set LegendEntries = Legend.LegendEntries`\
`Dim objRS As GRecordset`\
\
\
`Dim j As Long`\
`For j = 1 To LegendEntries.Count`\
`    Set LegendEntry = LegendEntries.Item(j)`\
`    LegendEntry.LoadData`\
`    Set LegendEntry = Nothing`\
`Next`\
\
\
`mapView.Refresh True`\
\
