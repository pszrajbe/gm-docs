# SymbolFileProperties

The **SymbolFileProperties** interface is a generic interface used to
retrieve the properties of a symbol file/source.

[Typelib:]{style="font-weight: bold;"} PView   [ProgID:
]{style="font-weight: bold;"}n/a

  --------------------------- ------------------ -----
  Properties:                                     
  FileTypes                   String             r
  IsMultipleSymbols           Boolean            r
  Source                      String             r/w
  SymbolNames                 Array of Strings   r
  SymbolRendererDescription   String             r
  SymbolRendererName          String             r
  --------------------------- ------------------ -----

 

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| GetSymbolDescription              | \[in\] String strSymbolName\      |
|                                   | \[out,retval\] String ReturnValue |
+-----------------------------------+-----------------------------------+
| GetSymbolParameters               | \[in\] String strSymbolName\      |
|                                   | \[out,retval\] Variant            |
|                                   | ReturnValue                       |
+-----------------------------------+-----------------------------------+

 
