# Application Property

::: {align="left"}
  --
  --
:::

Description

The Application property, which is read-only, returns the Application
object in which the object is currently active.

Syntax

[object]{.variable}.

Application

\'////////////////////////////////////////////////////////////////////////\
\'//For graphic objects, such as Line2d or Circle2d, the outer
application\
\'//is returned, not the RAD2d Application object.\
\'//Use the RADApplication property to access the RAD Application
object.\
\'////////////////////////////////////////////////////////////////////////\
\
Dim objApplication As RAD2d.Application\
Set objApplication = objLine2d.Application.RADApplication
