**Remove Method Example\**
This example performs a check on the query name before adding the query
to the collection. If a duplicate named query exists in the collection,
the example displays a message box. Depending on the response to the
message box, the example either exits the procedure without appending
the query or removes and replaces the like-named query. If a duplicate
named query is not found in the collection, the new query is appended.\
\
Dim I As Integer, Queries As Queries, Response As Integer\
\
Set Queries = Doc.QueryFolder.QuerySubFolders(\"Queries\").Queries\
For I = 1 To Queries.Count\
  If Queries(I).Name = Query.Name Then\
    Response = MsgBox(\"A query exists with this name.\" \_\
        + Chr(13) + \"Replace existing Query?\", vbYesNo)\
    If Response = vbYes Then\
      Queries.Remove I\
      Exit For\
    Else\
      Exit Sub\
    End If\
  End If\
Next I\
Queries.Append Query\
\
Set Queries = Nothing\
