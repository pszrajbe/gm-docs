# Activate Method

::: {align="left"}
  --
  --
:::

Description

The Activate method defines the specified object as the active one.

For the Application object, this method activates the application frame
window (which brings the application to the foreground).

For a Document object, if there are multiple documents open, this method
defines a specific document as the active document.  This method
initiates the environment that is associated with the document so that
the window that is associated with the document is brought to the front
of all other windows.

For the Layer object, the Activate method can be used to bring the
specified object to the front of all others in the application.

This method can also be used on the Section, Sheet, or SheetWindow
objects to bring the specified object to the front of all others in the
application.

Syntax

[object]{.variable}.

Activate
