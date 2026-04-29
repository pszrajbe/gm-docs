# TextEdit Object

           

Description

The TextEdit object is a virtual object that has methods and properties
with which to manipulate the text definition of the associated text.

For the TextEdit object, there is always an active insert index or
selection.  Setting a property on the TextEdit object applies to the
current selection or to the text at the current insert index.

The SetSelect method assigns the beginning and ending values of a
specific range of text to select.  Regardless of the range defined with
the SetSelect method, the following methods and properties affect the
entire TextBox object definition:

                   Properties                      Methods

            \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

                   IsEmpty                      Clear

If a paragraph style is specified when using the SetSelect method of the
TextEdit object, the definition applies to only specific paragraphs that
contain part of the range.  If the range is defined Start = 0, End = 0,
the first paragraph is changed.  

The following methods and properties of the TextEdit object pertain to
this paragraph style definition:

                   Properties                       Methods

            \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

                   AfterSpacing              GetLineLeading

                   AspectRatio               SetLineLeading

                   BeforeSpacing

                   FirstLineIndent

                   LeftIndent

                   ParagraphAlignment

                   RightIndent

When using the SetSelect method, the following methods and properties of
the TextEdit object can be used to define a character style:

                   Properties                        Methods

            \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

                   Bold                              GetSelect

                   Characters                     GetTextSizeAndMethod

                  
Color                             SetTextSizeAndMethod

                   Font                              GetTextSize

                   InsertIndex                    SetTextSize

                   Italic                              

                   Language                       

                   LineSpacing                   

                   TextSize                        

                   Underline
