# Help Method

### Description

The **Help** method invokes online Help. Without arguments, this method
opens the help file assigned to the application. A help file other than
the assigned help file can be specified as an argument.

The **Help** method also accepts either a help context id or an index
term as an argument. If a help context identifier is supplied, the help
file (designated or default) opens to the topic corresponding to the
identifier. If an index term is supplied, the help file opens in one of
the following manners:

- If the supplied term is found in the help index and there is only one
  topic matching that entry, help opens to the corresponding topic.
- If the supplied term has multiple corresponding topics, the **Topics
  Found** dialog box appears listing all corresponding topics. A topic
  can then be selected from the list.
- If the supplied term is not found in the index, help is invoked at the
  **Index** tab. A topic can be selected from this list.

------------------------------------------------------------------------

**Note:** If both a help context identifier and an index term are
supplied, help is invoked with the topic corresponding to the help
context identifier.

------------------------------------------------------------------------

### Syntax

object.**Help(*helpfile, helpcontextID, helpstring*)**

### Elements

**object**

Required. The **Application** object.

**helpfile**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The name of the help file to invoke if not the
default help file. The .hlp extension must be included in the help file
name. The full path for the help file may be required if the file is not
in the default path or registered.

**helpcontextID**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The help context identifier for the topic that help
is to display.

**helpstring**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The index term for the topic that help is to display.

### Remarks

The [**HelpFileName**](GM_HelpFileName_Property.htm) property returns
the name of the default (assigned) help file name.
