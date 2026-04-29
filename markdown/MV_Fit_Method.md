# Fit Method

### Description

The **Fit** method re-calculates the view matrix so that all displayable
objects of this view would fit into the viewing area.

The **Fit** method should not be called unless the Map View contains
geometry. Otherwise, an error results.

### Syntax

object.**Fit**

### Elements

**object**

Required. The **GMMapview** object.

### Remarks

This method does not automatically repaint the Map View screen.
Therefore, use the **Refresh** method to display the fitted Map View.
