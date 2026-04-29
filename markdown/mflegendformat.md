### MFLegendFormat Object (Keigan Grid) {#t381294 .heading3}

The MFLegendFormat object provides the properties and methods used to
control the appearance of the map legend. The legend is composed of a
list of legend entries, each one corresponding to a map zone or a group
of map zones. Each legend entry is composed of one or more legend
elements that display information about the map zone or zones..

The color element is a rectangle displaying the color of the map zone or
zones; it provides a visual link between the map and the legend.
Generally, the color element is the only mandatory legend element.

The area element displays the area of the corresponding map zone or
zones. Area can be expressed as a cell count or using specified units of
measurement, such as hectares or square feet.

The percent element displays the area of the corresponding map zone or
zones as a percentage of the total map area.

The text element displays text describing or explaining the map zone or
zones. Legend text can be entered by the user; some map operations also
generate legend text indicating the origin of the map zones.

The value element displays the data value or values of the map zone or
zones.

## Properties {#p35211137 .heading2 fragmentid="900"}

- [[AreaFormat](areaformat.htm "AreaFormat Property (MFLegendFormat - Keigan Grid)"){#h384021
  .jumptemplate target="_self"}]{#p35211138}
- [[ColorFormat](colorformat.htm "ColorFormat Property (MFLegendFormat - Keigan Grid)"){#h384022
  .jumptemplate target="_self"}]{#p35211139}
- [[LabelHeight](labelheight.htm "LabelHeight Property (MFLegendFormat - Keigan Grid)"){#h384023
  .jumptemplate target="_self"}]{#p35211140}
- [[LabelWidth](labellwidth.htm "LabelWidth Property (MFLegendFormat - Keigan Grid)"){#h384024
  .jumptemplate target="_self"}]{#p35211141}
- [[PercentFormat](percentformat.htm "PercentFormat Property (MFLegendFormat - Keigan Grid)"){#h384025
  .jumptemplate target="_self"}]{#p35211142}
- [[TextFormat](textformat_kg_mfenginelib_mflegendformatobject_p.htm "TextFormat Property (MFLegendFormat - Keigan Grid)"){#h384026
  .jumptemplate target="_self"}]{#p35211143}
- [[ValueFormat](valueformat.htm "ValueFormat Property (MFLegendFormat - Keigan Grid)"){#h384027
  .jumptemplate target="_self"}]{#p35211144}

The properties of the MFLegendFormat object provide the information and
controls to:

- [Define the display appearance of the legend elements.]{#p35211146}
- [Define the display dimensions of the legend entry.]{#p35211147}

## Methods {#p35211148 .heading2 fragmentid="58763"}

- [[CalculateMinimumSize](calculateminimumsize.htm "CalculateMinimumSize Method (MFLegendFormat - Keigan Grid)"){#h384028
  .jumptemplate target="_self"}]{#p35211149}

The CalculateMinimumSize method determines the minimum legend entry
display size that will contain the legend elements.

## Remarks {#p35211151 .heading2 fragmentid="146480"}

  --------------------------------------------------------------------
  [Top of Page](# "Go to Top of this page"){.toolbar target="_self"}
  --------------------------------------------------------------------
