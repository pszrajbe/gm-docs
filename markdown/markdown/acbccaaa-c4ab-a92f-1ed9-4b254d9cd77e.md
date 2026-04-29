![Collapse
image](../icons/collapse_all.gif "Collapse image"){#collapseImage
style="display:none; height:0; width:0;"}![Expand
Image](../icons/expand_all.gif "Expand Image"){#expandImage
style="display:none; height:0; width:0;"}![](../icons/collapse_all.gif){#collapseAllImage
style="display:none; height:0; width:0;"}![](../icons/expand_all.gif){#expandAllImage
style="display:none; height:0; width:0;"}![](../icons/dropdown.gif){#dropDownImage
style="display:none; height:0; width:0;"}![](../icons/dropdownHover.gif){#dropDownHoverImage
style="display:none; height:0; width:0;"}![Copy
image](../icons/copycode.gif "Copy image"){#copyImage
style="display:none; height:0; width:0;"}![CopyHover
image](../icons/copycodeHighlight.gif "CopyHover image"){#copyHoverImage
style="display:none; height:0; width:0;"}

:::: {#header}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [![](../icons/collapse_all.gif){#toggleAllImage .toggleAll} Collapse AllExpand All ]{onclick="ExpandCollapseAll(toggleAllImage)" style="cursor:default;" onkeypress="ExpandCollapseAll_CheckKey(toggleAllImage, event)" tabindex="0"}    [![](../icons/dropdown.gif){#devlangsDropdownImage} Code: All Code: Multiple Code: C# Code: Visual Basic Code: Visual C++ ]{#devlangsDropdown .filter tabindex="0"}
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

::: {#devlangsMenu}
C#\

Visual Basic\

Visual C++\
:::

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [Intergraph Grid Analysis Platform]{#runningHeaderText}
  [RasterAdaptorParameterUpdateEventArgs Class]{#nsrTitle}
  [Members](d05e4284-3d1a-e383-f9b3-7f644a33998f.htm) [See Also](#seeAlsoToggle){onclick="OpenSection(seeAlsoToggle)"} [[Send Feedback](javascript:SubmitFeedback('','Intergraph%20Grid%20Analysis%20Platform','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback');)]{#headfeedbackarea .feedbackhead}
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  --
  --
::::

::::::::::::::: {#mainSection}
:::::::::::: {#mainBody}
::: {#allHistory .saveHistory onsave="saveAll()" onload="loadAll()"}
:::

[]{style="color: DarkGray"}

::: summary
Event for handling of changes on RasterAdaptor objects
:::

**Namespace:** [Intergraph.GridAnalysis](74fb9d91-dbbd-f63d-26fd-744afffdae26.htm)\
**Assembly:** [GridAnalysis]{sdata="assembly"} (in GridAnalysis.dll)
Version: 1.0.0.0 (1.0.0.5)

# [![](../icons/collapse_all.gif){#syntaxToggle .toggle}Syntax]{onclick="ExpandCollapse(syntaxToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(syntaxToggle, event)" tabindex="0"} {#syntax .heading}

:::: {#syntaxSection .section style=""}
::: {#syntaxCodeBlocks .code}
[]{codelanguage="CSharp"}

+-----------------------------------------------------------------------+
| C#                                                                    |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public class RasterAdaptorParameterUpdateEventArgs : EventArgs        |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="VisualBasicDeclaration"}

+-----------------------------------------------------------------------+
| Visual Basic                                                          |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| Public Class RasterAdaptorParameterUpdateEventArgs _                  |
|     Inherits EventArgs                                                |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="ManagedCPlusPlus"}

+---------------------------------------------------------------------------+
| Visual C++                                                                |
+===========================================================================+
| ``` {xml:space="preserve"}                                                |
| public ref class RasterAdaptorParameterUpdateEventArgs : public EventArgs |
| ```                                                                       |
+---------------------------------------------------------------------------+
:::
::::

# [![](../icons/collapse_all.gif){#remarksToggle .toggle}Remarks]{onclick="ExpandCollapse(remarksToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(remarksToggle, event)" tabindex="0"} {#remarks .heading}

::: {#remarksSection .section style=""}
The RasterAdaptorParameterUpdateEventArgs class contains event data that
allows a RasterAdaptor or chain of RasterAdaptors to react to a property
change. Typcially, when a property is changed on a RasterAdaptor
interface an event of this type will be raised. See
[RasterAdaptorInitializationType](8cfb9c45-ad9e-911e-513e-607600f9fb10.htm)
and
[FireParameterUpdatedEvent(RasterAdaptorInitializationType)](712cb445-11f1-fee7-464c-1207352504e1.htm)
:::

# [![](../icons/collapse_all.gif){#familyToggle .toggle}Inheritance Hierarchy]{onclick="ExpandCollapse(familyToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(familyToggle, event)" tabindex="0"} {#inheritance-hierarchy .heading}

::: {#familySection .section style=""}
[System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}Object](http://msdn2.microsoft.com/en-us/library/e5kfa45b){target="_blank"}\
  [System[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}EventArgs](http://msdn2.microsoft.com/en-us/library/118wxtk3){target="_blank"}\
    [Intergraph.GridAnalysis[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}RasterAdaptorParameterUpdateEventArgs]{.selflink}\
:::

# [![](../icons/collapse_all.gif){#seeAlsoToggle .toggle}See Also]{onclick="ExpandCollapse(seeAlsoToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(seeAlsoToggle, event)" tabindex="0"} {#see-also .heading}

::::: {#seeAlsoSection .section style=""}
::: seeAlsoStyle
[RasterAdaptorParameterUpdateEventArgs
Members](d05e4284-3d1a-e383-f9b3-7f644a33998f.htm)
:::

::: seeAlsoStyle
[Intergraph.GridAnalysis
Namespace](74fb9d91-dbbd-f63d-26fd-744afffdae26.htm)
:::
:::::
::::::::::::

:::: {#footer}
::: footerLine
![Footer image](../icons/footer.gif "Footer image"){width="100%"
height="3px"}
:::

[]{#feedback}[]{#fb .feedbackcss}
::::
:::::::::::::::
