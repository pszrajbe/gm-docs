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

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  [Intergraph Grid Analysis Platform]{#runningHeaderText}
  [VirtualRasterAdaptor[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}CreateCompatibleAdaptor[[\<]{.cs}[(Of ]{.vb}[\<]{.cpp}[(]{.nu}[\<\']{.fs}]{.languageSpecificText}[T]{.typeparameter}[[\>]{.cs}[)]{.vb}[\>]{.cpp}[)]{.nu}[\>]{.fs}]{.languageSpecificText} Method (RasterAdaptor)]{#nsrTitle}
  [VirtualRasterAdaptor Class](fe7e16a9-416a-f7a1-e25a-01ba4852695c.htm) [See Also](#seeAlsoToggle){onclick="OpenSection(seeAlsoToggle)"} [[Send Feedback](javascript:SubmitFeedback('','Intergraph%20Grid%20Analysis%20Platform','','','','%0\dYour%20feedback%20is%20used%20to%20improve%20the%20documentation%20and%20the%20product.%20Your%20e-mail%20address%20will%20not%20be%20used%20for%20any%20other%20purpose%20and%20is%20disposed%20of%20after%20the%20issue%20you%20report%20is%20resolved.%20%20While%20working%20to%20resolve%20the%20issue%20that%20you%20report,%20you%20may%20be%20contacted%20via%20e-mail%20to%20get%20further%20details%20or%20clarification%20on%20the%20feedback%20you%20sent.%20After%20the%20issue%20you%20report%20has%20been%20addressed,%20you%20may%20receive%20an%20e-mail%20to%20let%20you%20know%20that%20your%20feedback%20has%20been%20addressed.%0\A%0\d','Customer%20Feedback');)]{#headfeedbackarea .feedbackhead}
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

  --
  --
::::

:::::::::::::::: {#mainSection}
::::::::::::: {#mainBody}
::: {#allHistory .saveHistory onsave="saveAll()" onload="loadAll()"}
:::

[]{style="color: DarkGray"}

::: summary
Creates a new, empty VirtualRasterAdaptor object of a custom data type
with the same extents, projection, and supported value types as the
source RasterAdaptor
:::

**Namespace:** [Intergraph.GridAnalysis.RasterAdaptors.Translators](e048a708-81fe-0fe0-6330-18d54ae4463d.htm)\
**Assembly:** [GridAnalysis]{sdata="assembly"} (in GridAnalysis.dll)
Version: 1.0.0.0 (1.0.0.5)

# [![](../icons/collapse_all.gif){#syntaxToggle .toggle}Syntax]{onclick="ExpandCollapse(syntaxToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(syntaxToggle, event)" tabindex="0"} {#syntax .heading}

:::::: {#syntaxSection .section style=""}
::: {#syntaxCodeBlocks .code}
[]{codelanguage="CSharp"}

+-----------------------------------------------------------------------+
| C#                                                                    |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public static RasterAdaptor CreateCompatibleAdaptor<T>(               |
|     RasterAdaptor sourceRaster                                        |
| )                                                                     |
| where T : struct, new()                                               |
| ```                                                                   |
+-----------------------------------------------------------------------+

[]{codelanguage="VisualBasicDeclaration"}

+------------------------------------------------------------------------------+
| Visual Basic                                                                 |
+==============================================================================+
| ``` {xml:space="preserve"}                                                   |
| Public Shared Function CreateCompatibleAdaptor(Of T As {Structure, New}) ( _ |
|     sourceRaster As RasterAdaptor _                                          |
| ) As RasterAdaptor                                                           |
| ```                                                                          |
+------------------------------------------------------------------------------+

[]{codelanguage="ManagedCPlusPlus"}

+-----------------------------------------------------------------------+
| Visual C++                                                            |
+=======================================================================+
| ``` {xml:space="preserve"}                                            |
| public:                                                               |
| generic<typename T>                                                   |
| where T : value class, gcnew()                                        |
| static RasterAdaptor^ CreateCompatibleAdaptor(                        |
|     RasterAdaptor^ sourceRaster                                       |
| )                                                                     |
| ```                                                                   |
+-----------------------------------------------------------------------+
:::

::: {#parameters}
#### Parameters {.subHeading}

[sourceRaster]{.parameter}
:   Type:
    [Intergraph.GridAnalysis.RasterAdaptors[[.]{.cs}[.]{.vb}[::]{.cpp}[.]{.nu}[.]{.fs}]{.languageSpecificText}RasterAdaptor](862c0ff8-1f44-30fb-0d58-c086e17025b5.htm)\
    Specifies the source RasterAdaptor
:::

# [![](../icons/collapse_all.gif){#templatesToggle .toggle}Type Parameters]{onclick="ExpandCollapse(templatesToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(templatesToggle, event)" tabindex="0"} {#type-parameters .heading}

::: {#templatesSection .section style=""}

[T]{.parameter}
:   Specifies a base type for the raster data
:::

#### Return Value {#return-value .subHeading}

New and initialized VirtualRasterAdaptor object
::::::

# [![](../icons/collapse_all.gif){#seeAlsoToggle .toggle}See Also]{onclick="ExpandCollapse(seeAlsoToggle)" style="cursor:default;" onkeypress="ExpandCollapse_CheckKey(seeAlsoToggle, event)" tabindex="0"} {#see-also .heading}

:::::: {#seeAlsoSection .section style=""}
::: seeAlsoStyle
[VirtualRasterAdaptor Class](fe7e16a9-416a-f7a1-e25a-01ba4852695c.htm)
:::

::: seeAlsoStyle
[CreateCompatibleAdaptor
Overload](71b1fd2e-2d84-fe6f-262f-f73b85ea7fd9.htm)
:::

::: seeAlsoStyle
[Intergraph.GridAnalysis.RasterAdaptors.Translators
Namespace](e048a708-81fe-0fe0-6330-18d54ae4463d.htm)
:::
::::::
:::::::::::::

:::: {#footer}
::: footerLine
![Footer image](../icons/footer.gif "Footer image"){width="100%"
height="3px"}
:::

[]{#feedback}[]{#fb .feedbackcss}
::::
::::::::::::::::
