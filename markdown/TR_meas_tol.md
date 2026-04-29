# Role of Measurement Tolerance in Calculating Occurrence Values

The following four cases illustrate the role of measurement tolerance
during occurrence calculation.

### Case 1

Assume a measurement tolerance value of 1. Consider two input point
events, the first event **a** at 9 and the second event **b** at 9.75.
Input event **b** lies to the right of input event **a**, but within the
measurement tolerance from input event **a**.

![](meas_tol_1.gif){vspace="0" hspace="0" border="0"}

Result: The two events are assigned occurrence values of 1 and 2,
respectively.

### Case 2

Assume a measurement tolerance value of 1. Consider two input point
events, the first event **a** at 9, and the second event **b** at 10.25.
Input event **b** lies to the right of input event **a**, and outside
the measurement tolerance from input event **a**.

![](meas_tol_2.gif){vspace="0" hspace="0" border="0"}

Result: The two events are each assigned an occurrence value of 1.

### Case 3

Assume a measurement tolerance value of 0.5. Consider two input linear
events, the first event **A** spanning from 8 to 9, and the second event
**B** spanning from 8.75 to 9.75. Input event **B** overlaps input event
**A**, but the extent of overlap is within the proximity tolerance from
the end of input event **A**.

![](meas_tol_3.gif){vspace="0" hspace="0" border="0"}

Result: The two events are each assigned an occurrence value of 1.

### Case 4

Assume a measurement tolerance value of 0.5. Consider two input linear
events, the first event **A** spanning from 8 to 9, and the second event
**B** spanning from 8.25 to 9.25. Input event **B** overlaps input event
**A**, but the extent of overlap is more than the proximity tolerance
from the end of input event **A**.

![](meas_tol_4.gif){vspace="0" hspace="0" border="0"}

Result: The two events are assigned occurrence values of 1 and 2,
respectively.
