# LogModifications Procedure

### Description

The **LogModifications** procedure indicates whether entries are to be
inserted into the GDO Modification table when **CommitRevisionSet**,
**DiscardRevisionSet**, or **LockRevisionSet** is called.

### Syntax

**GTM.LogModifications(*LogMods*)**

### Elements

**LogMods**

***I/O***: Input ***R/O***: Required ***DataType***: BOOLEAN\
***Description***: Determines if modification logging should be
performed. By default, modification entries are added. To improve
performance, modification logging can be turned off. The value of this
setting will persist for the duration of the connection. Default value
is True.

### Remarks
