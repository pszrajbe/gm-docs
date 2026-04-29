### RollbackConflictResolution Method Example

Public Sub GTMExample()\
On Error GoTo ExitSub\
\
                Set m_DB = CreateObject(\"OracleOLTTRW.GDatabase\")\
                Call m_DB.OpenDatabase( \"Oracle\", , False, ,
\"Scott/Tiger\")\
                Set m_TransExt = m_DB.GetExtension(\"Transaction\")\
\
                Call m_TransExt.SetActiveRevisionSet(\"RevSet1\")\
                \
  \
                [\'Begin the conflict resolution session on the revision
set]{style="color:#009966"}\
                Call m_TransExt.BeginConflictResolution(\"RevSet1")\
\
                [\'Resolve the conflicts for the features whose
LTT_FEATURE_ID value is 1, 2, and 3 by selecting the\
                \'version of the feature in
RevSet1.]{style="color:#009966"}\
\
                Call
m_TransExt.ResolveConflicts(\"RevSet1",\"Schema1.Table1\",\"1,2,3\", 3,
gtmChild)\
\
                [\'Rollback the resolution of the conflicts. The
features that were resolved will still be in
conflict.]{style="color:#009966"}\
                Call
m_TransExt.**RollbackConflictResolution**(\"RevSet1")\
\
                Set m_TransExt = Nothing\
                m_DB.Close\
                Set m_DB = Nothing\
\
                Exit Sub\
ExitSub:\
                MsgBox Err.Description\
End Sub\
