# Rectifier Circuit Simulation (LTspice)

**Name:** Sijun Yan

------------------------------------------------------------------------

## 1. Objective

The purpose of this simulation is to analyze the behavior of a rectifier
circuit using LTspice.\
The input signal is an AC sine wave, and the goal is to observe how the
diode network affects the output waveform.

------------------------------------------------------------------------

## 2. Circuit Description

The circuit consists of:

-   AC voltage source: SINE(0 100 50)\
-   Two ideal diodes (D1 and D2)\
-   Three resistors:
    -   R1 = 2.2 kΩ
    -   R2 = 2.2 kΩ
    -   R3 = 2.2 kΩ

Transient analysis was performed using:

.tran 40ms

This allows observation of two full cycles of the 50 Hz input signal.

------------------------------------------------------------------------

## 3. Input Signal

The input voltage is:

Vin(t) = 100 sin(2π·50t)

This produces a sinusoidal waveform with:

-   Peak voltage = 100 V
-   Frequency = 50 Hz
-   Period = 20 ms

------------------------------------------------------------------------

## 4. Output Behavior

The output voltage was measured at node Vout (top of R3).

### Observation

The output waveform shows that:

-   Only one polarity of the input signal appears at the output.
-   The negative half cycles are blocked by the diodes.
-   The output resembles a rectified waveform.

### Explanation

During the positive half cycle: - The diode oriented toward the output
becomes forward biased. - Current flows through R1 → R2 → R3. - Output
voltage rises.

During the negative half cycle: - The diodes become reverse biased. -
Current flow is blocked. - Output voltage drops.

Thus, the circuit behaves as a rectifier that allows current flow only
in one direction.

------------------------------------------------------------------------

## 5. Voltage Division Effect

Because R1, R2, and R3 are equal, the output voltage is reduced compared
to the input.

The resistors form a voltage divider, so the output amplitude is lower
than the source peak.

------------------------------------------------------------------------

## 6. Conclusion

The simulation demonstrates the rectifying behavior of diodes:

-   The circuit converts an AC input signal into a unidirectional
    output.
-   Diodes control current direction.
-   The resistor network affects output amplitude.

The simulated waveform matches theoretical expectations for this
rectifier configuration.
