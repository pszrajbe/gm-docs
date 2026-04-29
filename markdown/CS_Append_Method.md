# Append Method

### Description

The **Append** method adds an existing **Link** object to the
**TransLinks** collection, which represents an ordered transformation
chain.

The **Append** method may also strengthen the transformation chain when
adding the link to the chain. An example of strengthening would be to
add one or more datum transformations between two coordinate systems on
different datums.

### Syntax

object.**Append(*lpLink, Strengthen, DirectionToStrengthen*)**

### Elements

**object**

Required. The **TransLinks** object.

**lpLink**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Link object\
***Description:*** The **Link** object to append.

**Strengthen**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Boolean flag dictating whether links should be added
(if possible) between the old last link and this new last link to
"strengthen" the chain. A **True** value means to strengthen.

**DirectionToStrengthen**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Constant\
***Description:*** Transformation direction in which the TM is to
determine its ability to strengthen the chain transformation. This
argument is required if the *Stengthen* argument is **True*.***
Currently the only strengthening performed by the **Append** method is
the addition of one or more datum transformation links between two
coordinate system links. Because all such datum transformations
currently available are bi-directional and transformation between two
coordinate systems is also bi-directional, there is typically no
difference between specifying the forward or inverse direction with the
**Append** method. Internally GeoMedia defaults to using
***cstdForward*** for this argument.

[![](list.gif){border="0" width="12"
height="11"}](CS_untitled00000099.htm) Select to display values for this
argument.

### Remarks

The **TransLinks** transformation chain exists to transform coordinates
between the reference spaces of the coordinate system which is a member
of the **CoordSystemsMgr** object (**CoordSystemsMgr.CoordSystem**) and
the reference space(s) of an alternate coordinate system or reference
space which is defined within the **AltCoordSystemPath** which owns the
**TransLinks** collection, where that **AltCoordSystemPath** exists
within an **AltCoordSystemPaths** collection owned by the same
**CoordSystemsMgr**. Therefore, the **CoordSystemsMgr.CoordSystem** is
required to be the first link in the transformation chain. The
**TransLinks** object automatically fulfills this requirement; thus the
first call to **TransLinks.Append** actually results in the given link
becoming the second link in the chain (assuming no strengthening
occurs). **Link** objects accumulate sequentially in the forward
direction.

The **Link** object is validated against the **Link** object that
immediately precedes it in the collection (for the first link appended
by a user, this implies it will be validated against the
**CoordSystemsMgr.CoordSystem** link). This is to ensure that there is
at least one match between the output point types of the preceding link
and the input point types of the link being added. If valid, the
**Append** method adds the link.

The **Link** object being appended to the **TransLinks** collection must
itself already be a member of a **Links** collection, where both the
**Links** and **TransLinks** collections in question are members of the
same **AltCoordSystemPath** object.
