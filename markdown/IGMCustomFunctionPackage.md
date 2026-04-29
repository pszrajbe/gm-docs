# IGMCustomFunctionPackage / FunctionParameter / FunctionParameters

The [IGMCustomFunctionPackage]{style="font-weight: bold;"} lets you
develop and install a custom function into the expression system, making
the system extensible to solving a broader range of application-specific
problems.

**Typelib:**   **ProgID:** n/a

  ---------------------- -------------------- -----
  Properties:                                  
  ActiveFunctionIndex    Long                 r/w
  CoordSystemRecordset   GRecordset           r
  EOF                    Boolean              r
  FunctionCount          Long                 r
  FunctionParameters     FunctionParameters   r/w
  IsMultipleValues       Boolean              r
  SubType                Long                 r
  Type                   Integer              r
  Value                  Variant              r
  ---------------------- -------------------- -----

 

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| Close                             |                                   |
+-----------------------------------+-----------------------------------+
| GetFunctionDefinition             | \[in\] Long ActiveFunctionIndex\  |
|                                   | \[out, retval\] Variant           |
+-----------------------------------+-----------------------------------+
| MoveNext                          |                                   |
+-----------------------------------+-----------------------------------+
| Reset                             |                                   |
+-----------------------------------+-----------------------------------+
| Validate                          |                                   |
+-----------------------------------+-----------------------------------+

Since most functions have parameters, the
[FunctionParameter]{style="font-weight: bold;"} object is used for
encapsulating these heterogeneous sub-expressions.

  ---------------------- ------------ ---
  Properties:                          
  CoordSystemRecordset   GRecordset   r
  EOF                    Boolean      r
  IsMultipleValues       Boolean      r
  SubType                Long         r
  Type                   Integer      r
  Value                  Variant      r
  ---------------------- ------------ ---

 

  ---------- ---
  Methods:    
  MoveNext    
  Reset       
  Validate    
  ---------- ---

The [FunctionParameters]{style="font-weight: bold;"} object is a
collection of [FunctionParameter]{style="font-weight: bold;"} objects.

+--------------------------+-------------------------------+---+
| Properties:              |                               |   |
+--------------------------+-------------------------------+---+
| Count                    | Long                          | r |
+--------------------------+-------------------------------+---+
| Item                     | \[in\] Long lIndex,\          | r |
|                          | \[out, retval\]               |   |
|                          | FunctionParameter             |   |
+--------------------------+-------------------------------+---+

 
