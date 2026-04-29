### MFColor Object (Keigan Grid) {#t382932 .heading3}

The MFColor object defines a map color in RGB (Red, Green, Blue), CMY
(Cyan, Magenta, Yellow), or HSL (Hue, Saturation, Lighness) color space.
Colors are uniquely defined by the numerical values assigned to the
three components, each of which can range from 0 to 255.

When all three RGB components have value 255, white is produced. When
all three RGB components have value 0, black results.

In the CMYcolor space, when all three components have value 255, black
is produced. When all three components have value 0, white results.

In the HSL color space, when the \"H\" and \"L\" components have value
255, and the \"S\" component has value 0, white is produced. When the
\"H\" component has value 255, and the other two components have the
value 0, black results.

The \"transparent\" color can also be assigned. \"Transparent\" is
relevant mainly when raster maps are overlaid; \"transparent\" cells
allow the overlaid cells to be visible.

## Properties {#p35175670 .heading2 fragmentid="900"}

- [[Blue](blue.htm "Blue Property (MFColor - Keigan Grid)"){#h383839
  .jumptemplate target="_self"}]{#p35175671}
- [[Color](color_kg_mfenginelib_mfcolorobject_p.htm "Color Property (MFColor - Keigan Grid)"){#h386488
  .jumptemplate target="_self"}]{#p35175672}
- [[Green](green.htm "Green Property (MFColor - Keigan Grid)"){#h383838
  .jumptemplate target="_self"}]{#p35175673}
- [[IsTransparent](istransparent.htm "IsTransparent Property (MFColor - Keigan Grid)"){#h386489
  .jumptemplate target="_self"}]{#p35175674}
- [[Red](red.htm "Red Property (MFColor - Keigan Grid)"){#h383837
  .jumptemplate target="_self"}]{#p35175675}

The properties of the MFColor object provide the following information:

- [The Red, Green, and Blue values defining the map color.]{#p35175677}
- [A flag indicating whether the color is the \"Transparent\"
  color.]{#p35175678}
- [The OLE_COLOR value.]{#p35175679}

## Methods {#p35175680 .heading2 fragmentid="58763"}

- [[GetCMY](getcmy.htm "GetCMY Method (MFColor - Keigan Grid)"){#h386490
  .jumptemplate target="_self"}]{#p35175681}
- [[GetHSL](gethsl.htm "GetHSL Method (MFColor - Keigan Grid)"){#h386491
  .jumptemplate target="_self"}]{#p35175682}
- [[GetRGB](getrgb.htm "GetRGB Method (MFColor - Keigan Grid)"){#h386492
  .jumptemplate target="_self"}]{#p35175683}
- [[Invert](invert.htm "Invert Method (MFColor - Keigan Grid)"){#h386493
  .jumptemplate target="_self"}]{#p35175684}
- [[Random](random.htm "Random Method (MFColor - Keigan Grid)"){#h386494
  .jumptemplate target="_self"}]{#p35175685}
- [[SetCMY](setcmy.htm "SetCMY Method (MFColor - Keigan Grid)"){#h386495
  .jumptemplate target="_self"}]{#p35175686}
- [[SetHSL](sethsl.htm "SetHSL Method (MFColor - Keigan Grid)"){#h386496
  .jumptemplate target="_self"}]{#p35175687}
- [[SetRGB](setrgb.htm "SetRGB Method (MFColor - Keigan Grid)"){#h386497
  .jumptemplate target="_self"}]{#p35175688}
- [[Transparent](transparent.htm "Transparent Method (MFColor - Keigan Grid)"){#h386498
  .jumptemplate target="_self"}]{#p35175689}

The methods of the MFColor object provide the following controls:

- [Get the Cyan, Magenta and Yellow values that define a map
  color.]{#p35175691}
- [Get the values of the Red, Green, and Blue properties that define a
  map color.]{#p35175692}
- [Get the Hue, Saturation, and Lightness values that define a map
  color.]{#p35175693}
- [Replace the values of the Red, Green, and Blue properties to yield
  the inverse of the original color.]{#p35175694}
- [Supply random values for the Red, Green, and Blue properties to give
  a random color.]{#p35175695}
- [Set the value of the Red, Green, and Blue properties to define a map
  color.]{#p35175696}
- [Set the value of the Red, Green, and Blue properties to define a map
  color defined in CMY space.]{#p35175697}
- [Set the value of the Red, Green, and Blue properties to define a map
  color defined in HSL space.]{#p35175698}
- [Set the map color to \"transparent.\"]{#p35175699}

## Remarks {#p35175700 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
