# Image Style Properties

This section describes the properties for image style objects.

The properties described are utilized by the renderer for images to
modify the presentation of the images. The actual rendering of the
images will be done by the raster engines or Rascore. An exception to
this is the binary properties. Rascore will continue to handle binary
images.

### Properties Defined in [General Style Properties](DY_GeneralStyle_Property.htm)

  ---------------------------------- ----------------------------------------
  **Name**                           **Value**
  CommonControlProgID property       \"GMImageStyleCtl.GMImageStyleCommon\"
  DefinitionControlProgID property   \"GMImageStyleCtl.GMImageStyle\"
  Displayable property               True
  Locatable property                 True
  Purpose property                   gmgroPurposeCoverage
  RendererName property              gmgroRendererNameImage
  StyleType property                 \"Image\" (stored in resource)
  UnitType property                  gmgroUnitTypeNonscalingPaper
  ---------------------------------- ----------------------------------------

### Properties Specific to this Style

- [BandAssignments Property](DY_BandAssignments_Property.htm)
- [BinaryBackgroundColor
  Property](DY_BinaryBackgroundColor_Property.htm)
- [BinaryForegroundColor
  Property](DY_BinaryForegroundColor_Property.htm)
- [Brightness Property](DY_Brightness_Property.htm)
- [Contrast Property](DY_Contrast_Property.htm)
- [InvertedDisplay Property](DY_InvertedDisplay_Property.htm)
- [Translucency Property](DY_Translucency_Property.htm)
- [TransparentColor (ImageStyle)
  Property](DY_TransparentColor(ImageStyle)_Property.htm)
- [TransparentPixelValues
  Property](DY_TransparentPixelValues_Property.htm)
