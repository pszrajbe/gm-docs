# ProjAlgorithmStrings Object

### Description

The **ProjAlgorithmStrings** collection object contains an entry for
each predefined projection algorithm available for the projection space.
Items in this collection are static; that is, entries cannot be
modified, added, or deleted.

Typically, the **ProjAlgorithmStrings.Item** method is used to supply a
character string as input to the **ProjSpace**.**ProjAlgorithmStr**
property. Setting the **ProjSpace**.**ProjAlgorithmStr** property
assigns a projection algorithm to the projection space.

### Remarks

Note that this object contains a snapshot of the names of all the
projection algorithms supported at the time of its creation.
