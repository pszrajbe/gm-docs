# SQLParameter / SQLParameters

**SQLParameter** interface contains an SQL parameter as an object.

**Typelib:**    **ProgID:**

+-----------------------------------------------+---------------+-----+
| **Properties:**                               |               |     |
+-----------------------------------------------+---------------+-----+
| Name                                          | String        | r/w |
+-----------------------------------------------+---------------+-----+
| Size                                          | Long          | r/w |
+-----------------------------------------------+---------------+-----+
| Type                                          | Short         | r/w |
+-----------------------------------------------+---------------+-----+
| Value                                         | Variant       | r/w |
+-----------------------------------------------+---------------+-----+
| Name                                          | String        | r/w |
+-----------------------------------------------+---------------+-----+
| SQLParameters                                 | Collection    | r   |
|                                               | Object        |     |
+-----------------------------------------------+---------------+-----+

 

**SQLParameters** interface is a collection of **SQLParameter** objects.

  ----------------- ------- ---
  **Properties:**            
  Count             Short   r
  ----------------- ------- ---

 

  -------------- -------------------------------------
  **Methods:**    
  Append         \[in\] SQLParameter\* pSQLParameter
  Delete         \[in\] BSTR Name
  Item           \[in\] BSTR Name
                 \[in\] SQLParameter\* pSQLParameter
  -------------- -------------------------------------

 
