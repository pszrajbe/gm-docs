# ExecutePrint Method

### Description

The **ExecutePrint** method prints the contents of a Map View. This
method has optional arguments. These arguments specify the preference
set, the scale bar, the north arrow, the output file name, the
progress/interrupt dialog, and the legend view control.

  -------------------------- --------------- -------------------------------------------------------------
  **Name**                   **Value**       **Description**
  Print.Center               True or False   Center to page(s)
  Print.DesignLength         double number   Custom print scale ground value (for paper to ground ratio)
  Print.DesignScale          double number   Print scale
  Print.FitType              long number     0= Scale File; 1=Custom Fit; 2=Best Fit
  Print.NumCopies            long number     Number of copies to print
  Print.Orientation          long number     0=Portrait; 1=Landscape
  Print.OverlapPageMargins   True or False     ---
  Print.PagesTall            long number     1
  Print.PagesWide            long number     1
  Print.PaperLength          double number   Custom print scale paper value (for paper to ground ratio)
  Print.PaperName            string          \"Letter\", \"Legal,\" etc. Printer specific
  Print.PaperSizeNumber      long number     Printer specific
  Print.Printer              string          Printer name
  Print.XOrigin              double number   Left margin
  Print.XRight               double number   Right margin
  Print.YBottom              double number   Bottom margin
  Print.YOrigin              double number   Top margin
  -------------------------- --------------- -------------------------------------------------------------

### Syntax

object.**ExecutePrint(*\[preferenceSet\], \[scaleBar\], \[northArrow\],
\[outFile\], \[interruptDialog\], \[legendView\]*)**

### Elements

**object**

Required. The **GMMapview** object.

**preferenceSet**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The pointer to a preference set that contains the
print set up. This argument uses the Print.xxx keys located in the
registry under
HKCU\\Software\\Intergraph\\GeoMedia\\\<version\>\\PreferenceSet. These
are typically set using the Page Setup command.

**scaleBar**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The pointer to a scale bar object.

**northArrow**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The pointer to a north arrow object.

**outFile**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The output file name.

**interruptDialog**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The flag to diplay the progress/interrupt dialog.

**legendView**

***I/O:*** Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The pointer to the legend view control. The legend
view control is printed if it overlaps the mapview.

### Return Value

***DataType***: Long\
***Description***: If the method is executed successfully, the return
value is 0; otherwise, the return value is the error number.
