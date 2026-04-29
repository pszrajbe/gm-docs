[]{#2a397769}

# Item Method

(Object by name or index)

# 

### Description

The **Item** method returns the **Observation** object specified by the
index within the **Observations** collection.

### Syntax

object.**Item(*Index*)**

### Elements

**object**

Required. The **Observations** object.

**Index**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The index in the collection of the **Observation**
object to return. This variant argument may contain either the name
string or the integer index number for the **Observation** object to
return.

### Return Value

***DataType:*** Observation Object\
***Description***: The specified **Observation** object from the
collection

### Remarks

Numeric indices in the **Observations** collection begin with the value
1.

If more than one **Observation** in the collection have been given the
same name and the variant index argument contains a name string, the
first such **Observation** found in the collection will be the one which
is returned.

A call to this method using an invalid index (name or number) results in
no error, but a null object pointer is returned.
