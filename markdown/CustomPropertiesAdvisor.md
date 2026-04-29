# CustomPropertiesAdvisor

The **CustomPropertiesAdvisor** interface us used to customize the
Properties operation.

[Typelib: ]{style="font-weight: bold;"}PCVsr  [ProgID:
]{style="font-weight: bold;"}PCVsr.CustomPropertiesAdvisor

  ------------------ ------------ ---
  Properties:                      
  AlwaysShowDialog   Boolean      r
  DialogCancelled    Boolean      r
  Geometry           Object       r
  ReadOnly           Boolean      r
  Recordset          GRecordset   r
  ------------------ ------------ ---

 

+:----------------------------------+:----------------------------------+
| **Events**                        |                                   |
+-----------------------------------+-----------------------------------+
| BeginDisplayPropertiesDialog      | \[out\] Boolean Cancel,\          |
|                                   | \[out\] Boolean DialogCancelled   |
+-----------------------------------+-----------------------------------+
| BeginProperties                   | \[out\] Boolean Cancel,\          |
|                                   | \[out\] Boolean makeReadOnly,\    |
|                                   | \[out\] Boolean showDialog        |
+-----------------------------------+-----------------------------------+
| EndDisplayPropertiesDialog        |                                   |
+-----------------------------------+-----------------------------------+
| EndProperties                     |                                   |
+-----------------------------------+-----------------------------------+

 
