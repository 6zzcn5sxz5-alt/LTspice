# Rectifier with Capacitor Filter (LTspice)

Name: Sijun Yan

------------------------------------------------------------------------

## 1. Objective

The purpose of this simulation is to observe how adding a capacitor to a
rectifier circuit smooths the pulsating DC output and reduces ripple
voltage.

------------------------------------------------------------------------

## 2. Circuit Description

The circuit consists of:

-   AC voltage source: SINE(0 100 50)
-   Four ideal diodes (bridge rectifier configuration)
-   Load resistor: 2.2 kΩ
-   Filter capacitor connected in parallel with the load resistor

Transient analysis was performed using:

.tran 50ms

This allows observation of multiple cycles of the 50 Hz input signal.

------------------------------------------------------------------------

## 3. Operation Without Capacitor

A bridge rectifier converts AC into pulsating DC. The output contains
only positive half cycles, but the voltage drops to zero between peaks.

The output frequency is:

f_out = 2 × 50 Hz = 100 Hz

------------------------------------------------------------------------

## 4. Operation With Capacitor

After adding the capacitor in parallel with the load resistor:

-   The capacitor charges when the rectified voltage increases.
-   When the input voltage decreases below the capacitor voltage, the
    diodes turn off.
-   The capacitor discharges slowly through the load resistor.

As a result:

-   The output voltage becomes much smoother.
-   The waveform resembles DC.
-   A small ripple voltage appears instead of dropping to zero.

------------------------------------------------------------------------

## 5. Ripple Voltage Explanation

Ripple voltage depends on load current, frequency, and capacitance:

Vripple ≈ I_load / (f × C)

Increasing capacitance reduces ripple amplitude.

In this simulation, the ripple is small because the capacitor stores
energy between peaks.

------------------------------------------------------------------------

## 6. Conclusion

The simulation demonstrates that:

-   A bridge rectifier converts AC to pulsating DC.
-   Adding a capacitor significantly smooths the output.
-   The output voltage becomes closer to steady DC.
-   The behavior matches theoretical expectations of rectifier
    filtering.
