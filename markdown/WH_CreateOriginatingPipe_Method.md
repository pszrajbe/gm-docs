# CreateOriginatingPipe Method

### Description

The **CreateOriginatingPipe** method creates an **OriginatingPipe**
object. The **OriginatingPipe** object creates a recordset based on
specified query criteria (such as all Arterial features within a given
rectangular area). Furthermore, recordsets created through an
originating pipe provide access to extended recordset objects (such as
notification).

### Syntax

object.**CreateOriginatingPipe(*OriginatingPipe*)**

### Elements

**object**

Required. The **Connection** object.

**OriginatingPipe**

***I/O***: Output ***R/O:*** Required ***DataType:*** Object\
***Description:*** The **OriginatingPipe** object to create

### Remarks

A database connection must be established (**Connection.Connect** method
called) before the **CreateOriginatingPipe** method can be used.
Otherwise, an error results.
