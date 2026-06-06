Magnetic Proximity Meter with 7-Segment Display

This Arduino-based device uses a Hall effect sensor to detect magnetic fields and displays the proximity level on a 7-segment display. 
The closer a magnet gets, the higher the number shown (0-9). The SENSITIVITY variable adjusts 
the detection range—lower values detect magnets from farther away, making it easy to tune for different applications without changing the wiring.

 Description 
"Arduino-based magnetic proximity meter using a Hall effect sensor and 7-segment display. 
Displays 0 (magnet far) to 9 (magnet touching). Responds to both North and South poles equally. 
Sensitivity adjustable for different magnet strengths."

    ---A---
   |       |
   F       B
   |       |
    ---G---
   |       |
   E       C
   |       |
    ---D---  (DP)
    
Pins (bottom view, left to right with decimal point at bottom right):
Pin 1: E
Pin 2: D
Pin 3: DP (decimal point)
Pin 4: C
Pin 5: GND or VCC (common)
Pin 6: B
Pin 7: A
Pin 8: F
Pin 9: G
Pin 10: (sometimes unused or second common)



