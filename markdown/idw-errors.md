##### IDW Troubleshooting {#t367098 .heading5}

Here are error messages that may be encountered while using this
command, and some suggested remedies:

### Error, the original map data units are not compatible with the units specified in the \"To\" modifier. {#error-the-original-map-data-units-are-not-compatible-with-the-units-specified-in-the-to-modifier. .heading3}

The \"To\" modifier in the error message refers to the **Output
precision** field in the dialogue box. On the **Grid** tab, in the
**Layer** panel, click **Layer \> Information** to determine the units
of the **Source layer** and ensure the **Output precision** units are
compatible.

### Error, the specified \"Step\" value is outside the valid range (1-10). {#error-the-specified-step-value-is-outside-the-valid-range-1-10. .heading3}

The \"Step\" value in this error message refers to the **First pass grid
spacing** field in the **Recode** dialogue box, specify a fixed-point
value between 1 and 10 in the **First pass grid spacing** field.

### Error, the specified \"Step\" value is too large for the original map. Must be less than the number of rows/columns. {#error-the-specified-step-value-is-too-large-for-the-original-map.-must-be-less-than-the-number-of-rowscolumns. .heading3}

The \"Step\" value in this error message refers to the **First pass grid
spacing** field in the **Recode** dialogue box. On the **Grid** tab, in
the **Layer** panel, click **Layer \> Information** to determine the
number of rows/columns in the **Source layer**.
