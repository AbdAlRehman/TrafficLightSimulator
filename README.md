# Traffic Light System

An automatic, breadboard-based traffic light controller built with
**NE555P Timer** and **CD4017BE Decade Counter** ICs. The project
demonstrates clock generation, sequential logic, diode-based OR logic,
and adjustable timing without using a microcontroller or writing
software.

## Project Overview

The circuit continuously cycles through:

**Red → Yellow → Green → Yellow → Repeat**

It runs from a 9V DC battery. An NE555P timer configured in astable mode
generates clock pulses, while a CD4017BE counter advances through ten
output states. A diode matrix groups those states to produce the
traffic-light sequence.

A 20kΩ potentiometer adjusts the switching speed.

## Features

-   Automatic repeating traffic-light sequence
-   Red and Green each remain active for four clock counts
-   Yellow remains active for one clock count at each transition
-   Adjustable switching speed using a 20kΩ potentiometer
-   Power-on reset to start the counter at Q0 (Red)
-   9V battery-powered breadboard implementation
-   No microcontroller or programming required

## Components

  Component                          Quantity
  ----------------------------- -------------
  NE555P Timer IC                           1
  CD4017BE Decade Counter IC                1
  1N4148 diodes                            10
  Red, Yellow, and Green LEDs               3
  220Ω resistors                            3
  1.5kΩ resistors                           2
  22kΩ resistor                             1
  20kΩ potentiometer                        1
  4.7µF capacitor                           1
  1µF capacitor                             1
  9V battery with clip                      1
  Breadboard                                1
  Jumper wires                    As required

## How It Works

The circuit has three main stages.

### 1. Clock generation --- NE555P

The NE555P is configured as an astable multivibrator. It repeatedly
charges and discharges the 4.7µF timing capacitor, producing clock
pulses at Pin 3.

The 20kΩ potentiometer changes the timing and therefore adjusts how
quickly the traffic lights switch.

### 2. Sequential counting --- CD4017BE

The clock output from NE555P Pin 3 is connected to CD4017BE Pin 14
(Clock Input).

On each rising clock edge, the CD4017BE advances its active HIGH output
from Q0 through Q9. After Q9, the sequence returns to Q0.

### 3. Diode logic and LED outputs

Ten 1N4148 diodes combine the counter outputs into three LED groups. The
diodes provide OR-style output grouping while preventing reverse current
from flowing into other counter outputs.

Each LED has a 220Ω current-limiting resistor.

## Traffic-Light State Table

The following table shows the complete ten-state sequence:

  -----------------------------------------------------------------------------
      Clock Active     CD4017BE     Red         Yellow       Green     Signal
      State Output          Pin                                        
  --------- -------- ---------- ------------ ------------ ------------ --------
          0 Q0                3      1            0            0       Red ---
                                                                       Stop

          1 Q1                2      1            0            0       Red ---
                                                                       Stop

          2 Q2                4      1            0            0       Red ---
                                                                       Stop

          3 Q3                7      1            0            0       Red ---
                                                                       Stop

          4 Q4               10      0            1            0       Yellow
                                                                       --- Get
                                                                       Ready

          5 Q5                1      0            0            1       Green
                                                                       --- Go

          6 Q6                5      0            0            1       Green
                                                                       --- Go

          7 Q7                6      0            0            1       Green
                                                                       --- Go

          8 Q8                9      0            0            1       Green
                                                                       --- Go

          9 Q9               11      0            1            0       Yellow
                                                                       --- Slow
                                                                       Down
  -----------------------------------------------------------------------------

`1` means the LED is ON; `0` means it is OFF.

## Main Connections

### NE555P timer stage

-   Pin 8 (VCC) and Pin 4 (RESET) connect to +9V.
-   Pin 1 (GND) connects to ground.
-   Pin 3 (OUTPUT) connects to CD4017BE Pin 14.
-   Pins 2 (TRIGGER) and 6 (THRESHOLD) are connected together.
-   The 4.7µF capacitor connects from the joined Pins 2 and 6 to ground.
-   The two 1.5kΩ resistors and 20kΩ potentiometer form the timing
    network.

### CD4017BE counter stage

-   Pin 16 (VDD) connects to +9V.
-   Pin 8 (VSS) and Pin 13 (CLOCK ENABLE) connect to ground.
-   Pin 14 (CLOCK) receives the NE555P output.
-   Pin 15 (RESET) uses the 1µF capacitor and 22kΩ resistor power-on
    reset network.

### Diode and LED groups

  LED      CD4017BE outputs   Output pins
  -------- ------------------ -------------
  Red      Q0, Q1, Q2, Q3     3, 2, 4, 7
  Yellow   Q4, Q9             10, 11
  Green    Q5, Q6, Q7, Q8     1, 5, 6, 9

Each group is connected through its own 220Ω resistor to its LED. Follow
the diode polarity shown in the circuit diagram when assembling the
circuit.

## Hardware Implementation

The circuit was assembled on a solderless breadboard. The two ICs were
placed across the breadboard's center gap, followed by the NE555P timing
network, CD4017BE clock and reset connections, diode groups, resistors,
and LEDs.

**Implementation notes:** - Check resistor values before inserting
them. - Check the polarity of every 1N4148 diode. - Keep jumper wires
firmly seated. - Verify the IC pin orientation before powering the
circuit.

## Testing and Results

The completed prototype was tested against the expected state sequence.

  -----------------------------------------------------------------------
  Test                    Expected result         Reported result
  ----------------------- ----------------------- -----------------------
  NE555P clock output     Repeating clock pulses  Blinking pulse observed

  Power-on reset          Start at Q0 / Red       Started at Red

  Traffic-light sequence  Red (4) → Yellow (1) →  Correct sequence, no
                          Green (4) → Yellow (1)  overlapping lights

  Potentiometer control   Smooth speed adjustment Speed adjusted from
                                                  fast to slow

  Continuous operation    Stable operation        ICs and LEDs stayed
                          without overheating     cool
  -----------------------------------------------------------------------

### Troubleshooting

-   **Resistor values:** Values were rechecked using their colour bands
    and placed in the correct positions.
-   **Diode orientation:** A reversed diode in the Green group was
    corrected by turning it around.
-   **Loose connections:** Long, loose jumper wires were replaced with
    shorter, firmly seated wires.

## Applications

-   Educational demonstrations of timers, counters, and sequential logic
-   Traffic models and scale model cities
-   School zones, parking lots, and factory gates
-   Model railway crossings and entry/exit lane demonstrations

## Limitations

-   Controls only one traffic direction.
-   Uses fixed timing ratios and does not detect traffic volume.
-   Has no vehicle sensors, pedestrian button, or countdown display.
-   The breadboard prototype is intended for demonstration, not
    installation on public roads.
-   Its timing is shorter than typical real-world traffic-light
    intervals.

## Possible Future Improvements

-   Extend the design to a four-way intersection.
-   Add a pedestrian Walk/Don't Walk signal and push button.
-   Add a 7-segment countdown display.
-   Use an LDR to dim the LEDs in low-light conditions.
-   Move the final circuit to a permanent PCB.

## Concepts Demonstrated

-   Sequential logic
-   Clock generation using an NE555P astable circuit
-   Decade counting with the CD4017BE
-   Diode OR logic
-   State tables and output decoding
-   Power-on reset
-   Resistor and capacitor timing networks
-   Hardware testing and troubleshooting

## References

-   M. Morris Mano and Michael D. Ciletti, *Digital Design: With an
    Introduction to the Verilog HDL, VHDL, and SystemVerilog*, 6th
    Edition, Pearson.
-   Thomas L. Floyd, *Digital Fundamentals*, 11th Edition, Pearson.
-   Texas Instruments, *NE555 Precision Timers Datasheet* (SLFS022).
-   Texas Instruments, *CD4017B CMOS Counter/Divider Datasheet*
    (SCHS027).
-   Electronics-Tutorials.ws, "555 Timer Oscillator" and "CD4017 Decade
    Counter".

## Project Information

-   **Course:** Digital Logic Design (EE-202)
-   **Lab:** Lab 15 --- Open-Ended Lab
-   **Project:** Traffic Light System
-   **Institution:** Ziauddin University
-   **Group Leader:** Umair Ahmed (65)
-   **Team Members:** Abdul Rehman (71), Amna Fatima (99)
-   **Instructor:** Engr. Maryam Tariq
-   **Submission Date:** 24 November 2026
