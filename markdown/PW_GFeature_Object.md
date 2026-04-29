# GFeature Interface

### Description

The **GFeature** interface is used to model the structure and behavior
of one real world object. The feature class creates a feature through
the **GetFeature** method. During its lifetime, the feature can
transition through several states, as follows:

- Once created through the **GetFeature** method on the feature class
  object, the feature is either in an Uninitialized or an Initialized
  state. If the feature is uninitialized, the selection (a recordset)
  was not pointing to a valid record. This could occur if the selection
  was empty or the selection was pointing at the beginning or end of
  file. If the feature is initialized, the feature is bound to the
  active row in the selection (a recordset). The selection is passed as
  a parameter to the **GetFeature** method.
- A feature can be initialized when it is in an Initialized or
  Uninitialized state. It is initialized using the key(s) or bookmark of
  the selection. The state is set to Initialized.
- The feature can enter the New state from an Initialized or
  Uninitialized state. It enters the New state when the **AddNew**
  method is invoked on the feature. The act of doing this will bind the
  feature to a temporary physical feature.
- From the Initialized state, the feature can go into the Edit state if
  the **Edit** method is invoked on the feature.
- From either the Edit or New state, the feature can move back to its
  original state by invoking the **CancelUpdate** method on the feature.
  Canceling the update implies that no change will occur to the
  underlying data store.
- From either the Edit or New state, the feature can move to the
  Initialized state by invoking the **Update** method on the feature.
  For a New state, upon executing the **Update** method, the temporary
  physical feature is converted into a new physical feature in the
  underlying data store. In both cases, the feature is pointing to the
  new or edited feature.
- From the Initialized state, the feature can move into the
  Uninitialized state if the **Delete** method is invoked on the
  feature. In this state, the feature still exists in memory, but it is
  not bound to any data.
- From the Initialized or Uninitialized state, the feature can be
  released.
  ![](afm_gfeature.gif){vspace="0" hspace="0" border="0"}

### Remarks
