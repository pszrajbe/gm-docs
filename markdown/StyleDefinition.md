# StyleDefinition / StyleDefinitions / Primitive Styles

The **StyleDefinition** object contains information about how features
should be rendered, and information about additional substyles.

**Typelib:** PView  **ProgID:** GeoMedia.StyleDefinition

+----------------------------------------------+------------------+-----+
| **Properties:**                              |                  |     |
+----------------------------------------------+------------------+-----+
| Link                                         | StyleDefinition  | r   |
|                                              | Object           |     |
+----------------------------------------------+------------------+-----+
| Name                                         | String           | r/w |
+----------------------------------------------+------------------+-----+
| Parent                                       | Object           | r   |
+----------------------------------------------+------------------+-----+
| StyleDefinitions                             | StyleDefinitions | r   |
|                                              | Object           |     |
+----------------------------------------------+------------------+-----+
| StyleProperties                              | StyleProperties  | r   |
|                                              | Object           |     |
+----------------------------------------------+------------------+-----+

 

+--------------------------------+-----------------+
| **Methods:**                   |                 |
+--------------------------------+-----------------+
| Copy                           | \[ret\]         |
|                                | StyleDefinition |
|                                | ReturnValue     |
+--------------------------------+-----------------+
| CreateLink                     | \[ret\]         |
|                                | StyleDefinition |
|                                | ReturnValue     |
+--------------------------------+-----------------+

 

  ------------- ---
  **Events:**    
  Change         
  ------------- ---

The **StyleDefinitions** object is a collection that holds
**StyleDefinition** objects.

**Typelib:** PView  **ProgID:** GeoMedia.StyleDefinitions

+-----------------------+-----------------------+-----------------------+
| **Properties:**       |                       |                       |
+-----------------------+-----------------------+-----------------------+
| Count                 | Long                  | r/w                   |
+-----------------------+-----------------------+-----------------------+
| Item                  | \[in\] Variant        |                       |
|                       | vIndex,\              |                       |
|                       | \[ret\]               |                       |
|                       | SyleDefinition        |                       |
|                       | ReturnValue           |                       |
+-----------------------+-----------------------+-----------------------+

 

+-----------------------------------+-----------------------------------+
| **Methods:**                      |                                   |
+-----------------------------------+-----------------------------------+
| Append                            | \[in\] StyleDefinition            |
|                                   | pDefinition,\                     |
|                                   | \[in\] Variant vBeforeIndex       |
+-----------------------------------+-----------------------------------+
| Remove                            | \[in\] Variant vIndex\            |
|                                   | \[ret\] StyleDefinition           |
|                                   | ReturnValue                       |
+-----------------------------------+-----------------------------------+

 

### **Primitive Style Types:**

Style types are not objects per se, but they do have a formal identity
in the system. The name of the style type, as well as its other
identifying characteristics, are found in the
**StyleDefinition.StyleProperties** collection.  The various primitive
style types are described in terms of their additional rendering
properties (**StyleDefinition.StyleProperties**).

#### General Style Properties

  ------------------------- ----------- -----
  **Properties:**                        
  Animated                  Boolean     r/w
  CollectionIndex           Long        r/w
  CollectionRenderOrder     Long        r/w
  CommonControlProgID       String      r/w
  DefinitionControlProgID   String      r/w
  Displayable               Boolean     r/w
  Locatable                 Boolean     r/w
  Purpose                   Long        r/w
  RendererName              Boolean     r/w
  StartTime                 Date/Time   r/w
  StyleType                 String      r/w
  UnitType                  Long        r/w
  ------------------------- ----------- -----

 

#### HatchFillStyle Properties

  ------------------------- ------------------------ -----
  **Properties:**                                     
  Angle                     Double                   r/w
  CommonControlProgID       String                   r/w
  DefinitionControlProgID   String                   r/w
  Displayable               Boolean                  r/w
  LineStyle                 StyleDefinition Object   r/w
  Locatable                 Boolean                  r/w
  Purpose                   Long                     r/w
  RendererName              Boolean                  r/w
  ShiftX                    Double                   r/w
  ShiftY                    Double                   r/w
  Spacing                   Double                   r/w
  StyleType                 String                   r/w
  Texture                   String                   r/w
  UnitType                  Long                     r/w
  ------------------------- ------------------------ -----

 

#### Image Style Properties

  ------------------------- ----------------- -----
  **Properties:**                              
  BinaryBackgroundColor     Long (COLORREF)   r/w
  BinaryForegroundColor     Long (COLORREF)   r/w
  Brightness                Long              r/w
  Contrast                  Long              r/w
  CommonControlProgID       String            r/w
  DefinitionControlProgID   String            r/w
  Displayable               Boolean           r/w
  InvertedDisplay           Boolean           r/w
  Locatable                 Boolean           r/w
  Purpose                   Long              r/w
  RendererName              Boolean           r/w
  StyleType                 String            r/w
  Translucency              Long              r/w
  TransparentColor          Long (COLORREF)   r/w
  TransparentPixelValues    String            r/w
  UnitType                  Long              r/w
  ------------------------- ----------------- -----

 

#### PatternFillStyle Properties

  ------------------------- ------------------------ -----
  **Properties:**                                     
  CommonControlProgID       String                   r/w
  DefinitionControlProgID   String                   r/w
  Displayable               Boolean                  r/w
  FillMode                  Long                     r/w
  Locatable                 Boolean                  r/w
  PointStyle                StyleDefinition Object   r/w
  Purpose                   Long                     r/w
  RendererName              Boolean                  r/w
  Rotation                  Double                   r/w
  RotationOption            Long                     r/w
  ShiftX                    Double                   r/w
  ShiftY                    Double                   r/w
  SpacingX                  Double                   r/w
  SpacingY                  Double                   r/w
  StaggerDirection          Long                     r/w
  StaggerDistance           Double                   r/w
  StyleType                 String                   r/w
  Texture                   String                   r/w
  UnitType                  Long                     r/w
  ------------------------- ------------------------ -----

 

#### PatternLineStyle Properties

  ------------------------- ------------------------ -----
  **Properties:**                                     
  3DObject                  String                   r/w
  AdjustSpacing             Boolean                  r/w
  AltitudeMode              Long                     r/w
  AltitudeOffset            Double                   r/w
  AltitudeUsesZ             Boolean                  r/w
  CollectionRenderOrder     Long                     r/w
  CommonControlProgID       String                   r/w
  DefinitionControlProgID   String                   r/w
  Displayable               Boolean                  r/w
  EndingInset               Double                   r/w
  ExtrusionHeight           Double                   r/w
  ExtrusionUsesZ            Double                   r/w
  LineBoundaryOptions       Long                     r/w
  LineDiameter              Double                   r/w
  Locatable                 Boolean                  r/w
  Offset                    Double                   r/w
  PointStyle                StyleDefinition Object   r/w
  Position                  Long                     r/w
  Purpose                   Long                     r/w
  RendererName              Boolean                  r/w
  SideTexture               String                   r/w
  Spacing                   Double                   r/w
  StartingInset             Double                   r/w
  StyleType                 String                   r/w
  UnitType                  Long                     r/w
  VertexAngle               Double                   r/w
  ------------------------- ------------------------ -----

 

#### PictureStyle Properties

  ------------------------- ----------------- -----
  **Properties:**                              
  Alignment                 Long              r/w
  AltitudeMode              Long              r/w
  AltitudeOffset            Double            r/w
  AltitudeUsesZ             Boolean           r/w
  CommonControlProgID       String            r/w
  DefinitionControlProgID   String            r/w
  Displayable               Boolean           r/w
  Locatable                 Boolean           r/w
  OffsetX                   Double            r/w
  OffsetY                   Double            r/w
  Orientation               Long              r/w
  OverrideColor             Long (COLORREF)   r/w
  Purpose                   Long              r/w
  RendererName              Boolean           r/w
  Rotation                  Double            r/w
  RotationOption            Long              r/w
  Size                      Double            r/w
  Source                    String            r/w
  StyleType                 String            r/w
  Translucency              Long              r/w
  TransparentColor          Long (COLORREF)   r/w
  UnitType                  Long              r/w
  ------------------------- ----------------- -----

 

#### SimpleFillStyle Properties

  ------------------------- --------------- -----
  **Properties:**                            
  Color                     Long COLORREF   r/w
  CommonControlProgID       String          r/w
  DefinitionControlProgID   String          r/w
  Displayable               Boolean         r/w
  FillType                  Long            r/w
  Locatable                 Boolean         r/w
  Purpose                   Long            r/w
  RendererName              Boolean         r/w
  StyleType                 String          r/w
  Translucency              Long            r/w
  Texture                   String          r/w
  UnitType                  Long            r/w
  ------------------------- --------------- -----

 

#### SimpleLineStyle Properties

  ------------------------- -------------------------------- -----
  **Properties:**                                             
  3DObject                  String                           r/w
  AltitudeMode              Long                             r/w
  AltitudeOffset            Double                           r/w
  AltitudeUsesZ             Boolean                          r/w
  Color                     Long COLORREF                    r/w
  CommonControlProgID       String                           r/w
  CustomSequence            String                           r/w
  DashCap                   Long                             r/w
  DashOffset                Double                           r/w
  DefinitionControlProgID   String                           r/w
  Displayable               Boolean                          r/w
  EndCap                    Long                             r/w
  ExtrusionHeight           Double                           r/w
  ExtrusionUsesZ            Boolean                          r/w
  InteriorBoundaryTint      Boolean                          r/w
  LineBoundaryOptions       Long                             r/w
  LineDiameter              Double                           r/w
  LineJoin                  Long                             r/w
  Locatable                 Boolean                          r/w
  Offset                    Double                           r/w
  Purpose                   Long                             r/w
  RendererName              Boolean                          r/w
  SequenceType              Long                             r/w
  SequenceUnitMode          Long                             r/w
  SideTexture               String                           r/w
  StartCap                  Long or StyleDefinition Object   r/w
  StyleType                 String                           r/w
  Translucency              Long                             r/w
  UnitType                  Long                             r/w
  Width                     Double                           r/w
  ------------------------- -------------------------------- -----

 

#### SymbolStyle Properties

  ------------------------- ----------------- -----
  **Properties:**                              
  3DObject                  String            r/w
  Alignment                 Long              r/w
  AltitudeMode              Long              r/w
  AltitudeOffset            Double            r/w
  AltitudeUsesZ             Boolean           r/w
  CommonControlProgID       String            r/w
  DefinitionControlProgID   String            r/w
  Displayable               Boolean           r/w
  Locatable                 Boolean           r/w
  OffsetX                   Double            r/w
  OffsetY                   Double            r/w
  Orientation               Long              r/w
  OverrideColor             Long (COLORREF)   r/w
  Purpose                   Long              r/w
  RendererName              Boolean           r/w
  ReplaceWith3DObject       Boolean           r/w
  Rotation                  Double            r/w
  RotationOption            Long              r/w
  Scale                     Double            r/w
  Size                      Double            r/w
  Source                    String            r/w
  SymbolRendererName        String            r/w
  StyleType                 String            r/w
  Translucency              Long              r/w
  UnitType                  Long              r/w
  ------------------------- ----------------- -----

 

#### TextStyle Properties

  ------------------------- ------------------------------------- -----
  **Properties:**                                                  
  Alignment                 Long                                  r/w
  AltitudeMode              Long                                  r/w
  AltitudeOffset            Double                                r/w
  AltitudeUsesZ             Boolean                               r/w
  CharacterString           String                                r/w
  CommonControlProgID       String                                r/w
  DefinitionControlProgID   String                                r/w
  Displayable               Boolean                               r/w
  FontBold                  Boolean                               r/w
  FontItalic                Boolean                               r/w
  FontName                  String                                r/w
  FontSize                  Float                                 r/w
  FontStrikeout             Boolean                               r/w
  FontUnderline             Boolean                               r/w
  FrameSpacing              Double                                r/w
  FrameStyle                StyleDefinition Object (Area Style)   r/w
  FrameType                 Long                                  r/w
  HaloColor                 Long (COLORREF)                       r/w
  HaloTranslucency          Long                                  r/w
  HaloWidth                 Double                                r/w
  LineSpacing               Double                                r/w
  Locatable                 Boolean                               r/w
  OffsetX                   Double                                r/w
  OffsetY                   Double                                r/w
  Orientation               Long                                  r/w
  Purpose                   Long                                  r/w
  RendererName              Boolean                               r/w
  Rotation                  Double                                r/w
  RotationOption            Long                                  r/w
  StyleType                 String                                r/w
  TextJustification         Long                                  r/w
  Translucency              Long                                  r/w
  UnitType                  Long                                  r/w
  ------------------------- ------------------------------------- -----

 
