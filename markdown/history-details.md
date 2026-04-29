#### History {#t367401 .heading4}

On the **Grid** tab, in the **Layer** panel, click **Layer \> History.**

The History window records the underlying COM object(s) and parameters
used to create a selected grid layer, and the time it took for the
object(s) to execute. To open it:

- On the **Grid** tab, in the **Layer** panel, click **Layer \>
  History** and select a layer from the resultant list; or
- In the [Study Area
  list](list-detailssa.htm "Study Area List"){#h367618 .jumptemplate
  target="_self"}, select a layer, right-click to open the context menu,
  and choose **History**.

Layer history is generated automatically and is saved as part of the
grid layer. The History window displays the series of COM objects,
parameters, and input grid layers used to create the grid layer. This
can include the translator module and settings used to import the grid
layer, including the source file location. Entries are arranged
chronologically, with most recent items at the beginning.

Some Grid Analysis functions are based on a single COM object with a
name that is the same as or similar to that of the Grid Analysis
function. Other Grid Analysis functions are built out of several COM
objects. Because the History window displays the COM objects, and not
the Grid Analysis functions, this information is generally most useful
to developers and those who have some knowledge of the underlying
structure of the functions.

The time taken to execute a function is displayed at the end of the
History window entry for that function. This information is often useful
for general users as well as developers.

The History window can hold up to 32,000 characters, and text in it can
be copied, cut, pasted, and annotated using standard text editing
techniques. **Copy**, **Cut**, and **Paste** commands are accomplished
using the keyboard commands Ctrl+C, Ctrl+X, and Ctrl+V. Copied or Cut
text can be Pasted into other applications for editing or printing.
