# ExecuteSQL

The **ExecuteSQL** interface provides an interface mechanism via GDO to
pass through non-select SQL statements to the **GDatabase** object for
efficient insert, delete, and update operations in the underlying
database. It also provides an interface mechanism to execute stored
procedures and specify input/output parameters.

**Typelib:** ExecuteSQLExtensionLib  **ProgID:** n/a

+----------------------------------------+-------------------+-----+
| Properties:                            |                   |     |
+----------------------------------------+-------------------+-----+
| SQL                                    | String            | r/w |
+----------------------------------------+-------------------+-----+
| SQLParameters                          | Collection Object | r/w |
+----------------------------------------+-------------------+-----+

 

+:-----------------------+:---------------+
| Methods:               |                |
+------------------------+----------------+
| CreateSQLParameter     | \[in\] Variant |
|                        | Name\          |
|                        | \[in\] Variant |
|                        | Type\          |
|                        | \[in\] Variant |
|                        | Size\          |
|                        | \[in\] Variant |
|                        | Value\         |
|                        | \[out,retval\] |
|                        | SQLParameter\* |
|                        | ReturnValue    |
+------------------------+----------------+
| Close                  |                |
+------------------------+----------------+
| Execute                |                |
+------------------------+----------------+
