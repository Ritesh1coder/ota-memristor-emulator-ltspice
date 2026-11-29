# LTspice Simulation Plot Guide

This file is a quick reference for the LTspice simulations in this repository.

It tells the user:

- which simulation file to open,
- which waveform or X-Y graph to plot,
- which parameter or frequency setting is important,
- and what the simulation is intended to verify.

## Important notes

- Simulations 16 to 37 below are based directly on the plot notes recorded during the project.
- For simulations 1 to 15, the exact plot list was not preserved in the handwritten plot record. The plots shown here are the recommended verification plots reconstructed from the purpose, node names, circuit configuration, and project workflow.
- Some frequency-comparison `.asc` files were manually run at several frequencies. The file stored in the repository may contain only the last frequency value used before saving.
- When reproducing such a comparison, change the source frequency and transient command to the values listed below.
- For grounded memristor X-Y plots, the project convention is:

```text
Y = -I(V1)
X = V(V_in)
```

- For floating memristor X-Y plots, the project convention is:

```text
Y = I(V1)
X = V(VA)-V(VB)
```

---

# 1. Basic LTspice and OTA Verification

## Simulation 1

### File

```text
1 Basic resistive circuit.asc
```

### Recommended plots

```text
I(R1)
Voltage across R1
```

### Purpose

Basic LTspice verification using a voltage source and resistor.

---

## Simulation 2

### File

```text
2 Basic OTA implementation.asc
```

### Recommended plots

```text
Output voltage at the G1/R1 output node
I(R1)
```

### Purpose

Verify the first OTA-style voltage-controlled current-source implementation.

Circuit values stored in the schematic:

```text
Input voltage = 0.1 V
gm = 1 mS
Load = 1 kΩ
```

---

## Simulation 3

### File

```text
3 Modified OTA implementation.asc
```

### Recommended plots

```text
V(V_out)
I(R1)
```

### Purpose

Verify the modified OTA implementation.

Stored value:

```text
gm = 2 mS
```

---

## Simulation 4

### File

```text
4 Modified OTA implementation part 2.asc
```

### Recommended plots

```text
V(V_out)
I(R1)
```

### Parameter sweep

```text
.step param gm list 0.5m 1m 2m 5m
```

### Purpose

Observe how OTA output changes as transconductance `gm` changes.

---

## Simulation 5

### File

```text
5 OTA sub_circuit.asc
```

### Recommended plots

```text
V(V_out)
I(R1)
```

### Parameter sweep

```text
.step param gm list 0.5m 1m 2m 5m
```

### Purpose

Development-stage test associated with the `IDEAL_OTA.sub` model.

---

## Simulation 6

### File

```text
6 OTA_Symbol_Test.asc
```

### Recommended plots

```text
V(V_out)
I(R1)
```

### Parameter sweep

```text
.step param gm list 0.5m 1m 2m 5m
```

### Purpose

Verify the custom `IDEAL_OTA` LTspice symbol and subcircuit together.

---

## Simulation 7

### File

```text
7 VC_OTA_Test.asc
```

### Recommended plots

```text
V(V_out)
I(R1)
```

### Bias-voltage sweep

```text
.step param Vbias list 0 0.5 1
```

### Purpose

Verify the voltage-controlled OTA model and confirm electronic control of transconductance.

---

# 2. Grounded Memristor Simulations

## Simulation 8

### File

```text
8 Grounded_Memristor.asc
```

### Recommended plots

State voltage:

```text
V(V_state)
```

I-V hysteresis:

```text
-I(V1) vs V(V_in)
```

### Stored operating condition

```text
Input = SINE(0 0.45 500k)
C1 = 440 pF
.tran 0 10u 0 5n
```

### Purpose

Verify the basic grounded memristor and obtain the pinched hysteresis loop.

---

## Simulation 9

### File

```text
9 Grounded_Memristor (change f).asc
```

### Recommended plot

```text
-I(V1) vs V(V_in)
```

Optional state comparison:

```text
V(V_state)
```

### Frequency sweep

```text
.step param freq list 500k 4Meg 8Meg
```

### Purpose

Study the effect of input frequency on the grounded memristor hysteresis loop while keeping capacitance fixed.

---

## Simulation 10

### File

```text
10 Grounded_Memristor ( constant Cf ).asc
```

### Recommended plot

```text
-I(V1) vs V(V_in)
```

Optional state plot:

```text
V(V_state)
```

### Parameters

```text
.step param freq list 500k 4Meg 8Meg
.param CFCONST=220u
C1 = {CFCONST/freq}
```

### Purpose

Study the grounded memristor while keeping the product `C × f` approximately constant.

---

## Simulation 11

### File

```text
11 Verify electronic tunability by changing Gm1.asc
```

### Recommended plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### gm sweep

```text
.step param gm1 list 0.5m 1m 1.5m 2m
```

### Purpose

Verify electronic tunability by changing the transconductance of OTA1.

---

## Simulation 12

### File

```text
12  incremental  grounded memristor operation.asc
```

### Recommended plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Operating condition

```text
500 kHz
C1 = 440 pF
```

### Purpose

Verify incremental grounded memristor operation.

---

## Simulation 13

### File

```text
13 decremental grounded memristor operation.asc
```

### Recommended plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Operating condition

```text
500 kHz
C1 = 440 pF
```

### Purpose

Verify decremental grounded memristor operation and compare the state evolution with the incremental configuration.

---

## Simulation 14

### File

```text
14 Verify memory behavior using a pulse input ( incremental ).asc
```

### Recommended plots

```text
Input pulse voltage at V1
V(V_state)
```

### Pulse source

```text
PULSE(0 1 0 1n 1n 80n 300n)
```

### Transient command

```text
.tran 0 3u 0 0.5n
```

### Purpose

Verify incremental pulse-controlled state change and memory retention between pulses.

---

## Simulation 15

### File

```text
15 Verify memory behavior using a pulse input (decremental ).asc
```

### Recommended plots

```text
Input pulse voltage at V1
V(V_state)
```

### Pulse source

```text
PULSE(0 1 0 1n 1n 80n 300n)
```

### Transient command

```text
.tran 0 1.5u 0 0.5n
```

### Purpose

Verify decremental pulse-controlled state change and memory retention.

---

# 3. Double-Output OTA and Floating Memristor

## Simulation 16

### File

```text
16 DO_VC_OTA_Test.asc
```

### Recorded plots

```text
V(Vout_P)
V(Vout_N)
```

### Bias sweep

```text
.step param Vbias list 0 0.5 1
```

### Purpose

Verify the complementary outputs of the double-output voltage-controlled OTA.

---

## Simulation 17

### File

```text
17 Floating_Memristor_Incremental.asc
```

### Recorded plots

Time-domain signals:

```text
V(VA)
V(VB)
V(VA)-V(VB)
V(V_state)
-I(V1)
-I(V2)
I(V1)+I(V2)
```

I-V hysteresis:

```text
I(V1) vs V(VA)-V(VB)
```

### Operating condition

```text
VA = SINE(0 0.225 400k)
VB = SINE(0 0.225 400k 0 0 180)
C1 = 475 pF
```

### Purpose

Verify floating incremental operation, differential input voltage, terminal currents, current conservation, state evolution, and pinched hysteresis.

---

## Simulation 18

### File

```text
18 Floating_Memristor_Decremental.asc
```

### Recorded plots

```text
V(V_state)
I(V1)
I(V2)
I(V1)+I(V2)
```

I-V hysteresis:

```text
I(V1) vs V(VA)-V(VB)
```

### Purpose

Verify floating decremental operation and current conservation.

---

## Simulation 19

### File

```text
19 Frequency analysis of the floating memristor ( c fixed f variable ).asc
```

### Recorded plot

```text
I(V1) vs V(VA)-V(VB)
```

### Frequency sweep

```text
.step param freq list 500 10k 200k 400k
```

### Transient command

```text
.tran 0 {4/freq} 0 {1/(200*freq)}
```

### Purpose

Study the effect of frequency on floating-memristor hysteresis while capacitance remains fixed.

---

## Simulation 20

### File

```text
20 Frequency analysis of the floating memristor ( cf fixed ).asc
```

### Recorded plot

```text
I(V1) vs V(VA)-V(VB)
```

### Parameters

```text
.step param freq list 500 10k 200k 400k
.param CFCONST=190u
C1 = {CFCONST/freq}
```

### Purpose

Study floating-memristor hysteresis while maintaining approximately constant `C × f`.

---

## Simulation 21

### File

```text
21 Electronic tunability of the floating memristor(f,c constant , gm1 variable ).asc
```

### Recorded plots

```text
V(V_state)
I(V1) vs V(VA)-V(VB)
```

### gm sweep

```text
.step param gm1 list 0.5m 1m 1.5m 2m
```

### Purpose

Verify electronic tunability of the floating memristor.

---

## Simulation 22

### File

```text
22 Floating_Memristor_Pulse_Incremental.asc
```

### Recorded plots

```text
V(VA)-V(VB)
V(V_state)
I(V1)
I(V2)
I(V1)+I(V2)
```

### Pulse sources

```text
VA = PULSE(0 0.5 0 15n 15n 100n 1u)
VB = PULSE(0 -0.5 0 15n 15n 100n 1u)
```

### Purpose

Verify floating incremental pulse-memory behaviour and terminal-current conservation.

---

## Simulation 23

### File

```text
23 Floating_Memristor_Pulse_Decremental.asc
```

### Recorded plots

```text
V(V_state)
I(V1)
I(V2)
I(V1)+I(V2)
```

### Purpose

Verify floating decremental pulse-memory behaviour and current conservation.

---

# 4. Finite-Bandwidth OTA Study

## Simulation 24

### File

```text
24 NONIDEAL_OTA_AC_Test.asc
```

### Recorded plot

```text
V(V_out)
```

### Analysis

```text
.ac dec 100 1k 1Gig
```

### Purpose

Verify the AC response of the finite-bandwidth non-ideal OTA.

In the AC waveform viewer, inspect both magnitude and phase of `V(V_out)`.

---

## Simulation 25

### File

```text
25 Grounded_NonIdeal_OTA1_ 500khz 5Mhz and 10Mhz.asc
```

### Recorded plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Frequencies tested manually

```text
500 kHz
5 MHz
10 MHz
```

### Transient settings used during comparison

500 kHz:

```text
.tran 0 10u 0 0.5n
```

5 MHz:

```text
.tran 0 2u 0 0.1n
```

10 MHz:

```text
.tran 0 1u 0 0.05n
```

### Purpose

Study finite OTA bandwidth in the grounded memristor and compare state swing and hysteresis at increasing frequency.

---

## Simulation 26

### File

```text
26 Grounded_Ideal_OTA1_ 500khz 5MHz 10Mhz.asc
```

### Recorded plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Frequencies tested manually

```text
500 kHz
5 MHz
10 MHz
```

### Purpose

Provide the ideal-OTA reference for comparison with Simulation 25.

---

# 5. OTA Parasitic Study

## Simulation 27

### File

```text
27 PARASITIC_OTA_Test.asc
```

### Recorded plots

```text
V(V_out)
I(V1)
I(R1)
```

### Purpose

Verify the standalone parasitic OTA model in transient operation.

---

## Simulation 28

### File

```text
28 Frequency response of PARASITIC_OTA.asc
```

### Plot-guide check

The original handwritten plot note says:

```text
V(V_state)
```

The uploaded `.asc` schematic does not contain a `V_state` node. It contains `V_out` and performs:

```text
.ac dec 100 1k 100Gig
```

Therefore, for this file the waveform that matches the actual schematic is:

```text
V(V_out)
```

### Purpose

Inspect the AC frequency response of the parasitic OTA.

### Status

```text
Please verify this one entry once in LTspice before treating it as final.
```

---

## Simulation 29

### File

```text
29 standalone parasitic verification.asc
```

### Recorded plots

```text
V(Vin_OTA)
V(V_out)
```

### Analysis

```text
.ac dec 100 1k 100Gig
```

### Purpose

Expose the input-capacitance effect using the added source resistance and compare the OTA input node with the output response.

---

## Simulation 30

### File

```text
30 Grounded_Parasitic_OTA1_500k ans 100Mhz.asc
```

### Recorded plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Frequencies tested

500 kHz:

```text
.tran 0 10u 0 0.5n
```

100 MHz:

```text
.tran 0 100n 0 5p
```

### Purpose

Compare grounded-memristor behaviour with the parasitic OTA at low and very high frequency.

---

## Simulation 31

### File

```text
31 Grounded_ideal_OTA1_100Mhz.asc
```

### Recorded plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Operating condition

```text
100 MHz
.tran 0 100n 0 5p
```

### Purpose

Provide the ideal reference at 100 MHz for comparison with Simulation 30.

---

# 6. Full Non-Ideal OTA Study

## Simulation 32

### File

```text
32 FULL_NONIDEAL_OTA_AC_Test.asc
```

### Recorded plot

```text
V(V_out)
```

### Analysis

```text
.ac dec 100 1k 100Gig
```

### Purpose

Verify the AC behaviour of the complete OTA model containing finite bandwidth and parasitic elements.

Inspect both magnitude and phase of `V(V_out)`.

---

## Simulation 33

### File

```text
33 grounded full_non-ideal model.asc
```

### Recorded plots

```text
V(V_state)
-I(V1) vs V(V_in)
```

### Frequencies tested

500 kHz:

```text
.tran 0 10u 0 0.5n
```

10 MHz:

```text
.tran 0 1u 0 0.05n
```

### Purpose

Study the grounded memristor using the complete non-ideal OTA model.

---

# 7. Floating Ideal vs Full Non-Ideal Comparison

## Simulation 34

### File

```text
34 Floating_FULL_NONIDEAL_400k 5Mhz 10Mhz.asc
```

### Recorded plots

```text
V(V_state)
I(V1) vs V(VA)-V(VB)
```

### Frequencies and transient settings

400 kHz:

```text
.tran 0 10u 0 5n
```

5 MHz:

```text
.tran 0 2u 0 0.1n
```

10 MHz:

```text
.tran 0 1u 0 0.05n
```

### Purpose

Study the floating incremental memristor using the full non-ideal OTA at low, medium, and high frequency.

---

## Simulation 35

### File

```text
35 Floating_IDEAL_5Mhz 10Mhz.asc
```

### Recorded plots

```text
V(V_state)
I(V1) vs V(VA)-V(VB)
```

### Frequencies recorded in the plot notes

5 MHz:

```text
.tran 0 2u 0 0.1n
```

10 MHz:

```text
.tran 0 1u 0 0.05n
```

### Purpose

Provide the ideal floating incremental reference for comparison with Simulation 34.

---

## Simulation 36

### File

```text
36 Floating_decremental_FULL_NONIDEAL_400k 5Mhz 10Mhz.asc
```

### Recorded plots

```text
V(V_state)
I(V1) vs V(VA)-V(VB)
```

### Frequencies and transient settings

400 kHz:

```text
.tran 0 10u 0 5n
```

5 MHz:

```text
.tran 0 2u 0 0.1n
```

10 MHz:

```text
.tran 0 1u 0 0.05n
```

### Purpose

Study the floating decremental memristor using the full non-ideal OTA.

---

## Simulation 37

### File

```text
37 Floating_decremental_IDEAL_400k 5Mhz 10Mhz.asc
```

### Recorded plots

```text
V(V_state)
I(V1) vs V(VA)-V(VB)
```

### Frequency explicitly recorded in the plot notes

10 MHz:

```text
.tran 0 1u 0 0.05n
```

### Purpose

Provide the ideal floating decremental reference for comparison with Simulation 36.

---

# Quick Plot Expression Reference

## Grounded state voltage

```text
V(V_state)
```

## Grounded I-V hysteresis

```text
-I(V1) vs V(V_in)
```

## Floating differential input

```text
V(VA)-V(VB)
```

## Floating state voltage

```text
V(V_state)
```

## Floating I-V hysteresis

```text
I(V1) vs V(VA)-V(VB)
```

## Floating current-conservation check

```text
I(V1)+I(V2)
```

The current-sum trace should remain close to zero when terminal-current conservation is satisfied.

## OTA AC tests

```text
V(V_out)
```

Use the AC waveform viewer to inspect magnitude and phase.

---

# Reproducing Manually Tested Frequencies

Some `.asc` files in this repository were reused manually at several frequencies.

For example, a file may currently contain:

```text
SINE(0 0.45 10Meg)
```

because 10 MHz was the last simulation saved.

This does not mean only 10 MHz was tested.

For the full comparison, manually change the source frequency to the frequencies listed in this guide and use the corresponding transient command.

For floating simulations, change the frequency of both `VA` and `VB` together and preserve the 180-degree phase difference.

---

# Suggested Use of This Guide

Open the required `.asc` file in LTspice, run the simulation, then use the expression listed under that simulation.

For an X-Y hysteresis plot, use the complete expression directly, for example:

```text
-I(V1) vs V(V_in)
```

or

```text
I(V1) vs V(VA)-V(VB)
```

This file is intended as a reproducibility guide for the simulations stored in this repository.
