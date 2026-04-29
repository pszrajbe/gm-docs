# ThematicClassificationService

The **ThematicClassificationService** provides an interface for
specifying the properties and methods that are required to classify data
for an input legend entry object based on the specified classification
technique.

**Typelib:** PView     **ProgID:**
GeoMedia.ThematicClassificationService

+----------------------------------+-----------------------+-----+
| Properties:                      |                       |     |
+----------------------------------+-----------------------+-----+
| AttributeFieldNames              | Variant               | r/w |
+----------------------------------+-----------------------+-----+
| LegendEntry                      | LegendEntry Object    | r/w |
+----------------------------------+-----------------------+-----+

 

+:----------------------------------+:----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| ClassifyLegendEntry               | \[in\] GMCollection pColl         |
+-----------------------------------+-----------------------------------+
| CreateRangeClasses                | \[out\] GMCollection pColl,\      |
|                                   | \[in\] Variant                    |
|                                   | IClassificationTechnique,\        |
|                                   | \[in\] Variant INumberOfClasses,\ |
|                                   | \[in\] Variant                    |
|                                   | enumAdditionalIncludedItems,\     |
|                                   | \[in\] Variant vMinValue,\        |
|                                   | \[in\] Variant vMaxValue,\        |
|                                   | \[in\] Variant objColorSchemes,\  |
|                                   | \[in\] Variant                    |
|                                   | IColorSchemesIndex,\              |
|                                   | \[in\] Variant enumSortOrder      |
+-----------------------------------+-----------------------------------+
| CreateUniqueValueClasses          | \[out\] GMCollection pColl,\      |
|                                   | \[in\] Variant                    |
|                                   | IClassificationTechnique,\        |
|                                   | \[in\] Variant                    |
|                                   | enumAdditionalIncludedItems,\     |
|                                   | \[in\] Variant objColorSchemes,\  |
|                                   | \[in\] Variant                    |
|                                   | IColorSchemesIndex,\              |
|                                   | \[in\] Variant enumSortOrder      |
+-----------------------------------+-----------------------------------+
| GetLegenEntryClasses              | \[out\] GMCollection pColl        |
+-----------------------------------+-----------------------------------+

 
