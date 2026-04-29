# SetStatusBar Method

### Description

The **SetStatusBar** method displays a message in one of the application
window panels. Enter the message with the *retval* argument, and specify
the panel with the *nPanel* argument.

### Syntax

object.**SetStatusBar(*retval, nPanel*)**

### Elements

**object**

Required. The **Application** object.

**retval**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The message to display in the panel.

**nPanel**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The panel in which the message is to appear. This
argument can be a value between 1 and 3. A value of 1 specifies the
left-most panel; a value of 2 specifies the second panel from the left;
and so forth.

### Remarks
