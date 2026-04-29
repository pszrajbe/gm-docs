# CreateSQLParameter Method

### Description

The **CreateSQLParameter** method creates a new SQL parameter object for
the statement.

### Syntax

object.**CreateSQLParameter(*Name, Type, Size, Value*)**

### Elements

**object**

Required. The **ExecuteSQL** interface.

**Name**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The name of the SQL parameter; must match the name
used in the SQL string. This parameter is not case sensitive.

**Type**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: One of the GDO types. See the **Remarks** section for
a list of supported SQL parameter types.

**Size**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The length of the SQL parameter. It is only used for
character types.

**Value**

***I/O***: Input ***R/O***: Optional ***DataType***: Variant\
***Description***: The initial value for this SQL parameter. See the
[SQLParameter.Value](GD_ValueEX_Property.htm) property.

### Return Value

***DataType***: SQLParameter\*\
***Description***: The new SQL parameter object that is created.

### Remarks

The following table lists the supported GDO types that can be specified
for SQL parameters. The first column lists the supported SQL parameter
types. The second column lists the Oracle type that would naturally
correspond to the given SQL parameter type.

**SQL Parameter Type**

**Oracle Type (assumed)**

*xsqlBoolean*

NUMBER

*xsqlByte*

NUMBER

*xsqlInteger*

NUMBER

*xsqlLong*

NUMBER

*xsqlSingle*

NUMBER

*xsqlDouble*

NUMBER

*xsqlDate*

DATE

*xsqlText*

VARCHAR2

*xsqlSpatial*

MDSYS.SDO_GEOMETRY

*xsqlRecordset*

PL/SQL REF CURSOR
