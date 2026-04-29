# PreferenceSet

The [PreferenceSet]{style="font-weight: bold;"} object contains a saved
program setting that can be stored in the registry as a session
preference (i.e. available only during the current working session) or a
user preference (i.e. available during subsequent working sessions).

[Typelib:]{style="font-weight: bold;"} PService  
[ProgID:]{style="font-weight: bold;"} GMService.PreferenceSet

+-----------------------------------+--------------------+------------+
| Properties:                       |                    |            |
+-----------------------------------+--------------------+------------+
| RegistryPath                      | String             | r/w        |
+-----------------------------------+--------------------+------------+

 

+--------------------------+---------+
| Methods:                 |         |
+--------------------------+---------+
| Add                      | \[in\]  |
|                          | String  |
|                          | Name,\  |
|                          | \[out\] |
|                          | Variant |
|                          | Value   |
+--------------------------+---------+
| Delete                   | \[in\]  |
|                          | String  |
|                          | Name    |
+--------------------------+---------+
| GetValue                 | \[in\]  |
|                          | String  |
|                          | Name,\  |
|                          | \[out\] |
|                          | Variant |
|                          | Value   |
+--------------------------+---------+
| SetValue                 | \[in\]  |
|                          | String  |
|                          | Name,\  |
|                          | \[out\] |
|                          | Variant |
|                          | Value   |
+--------------------------+---------+
