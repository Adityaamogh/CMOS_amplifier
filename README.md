# Two-Stage CMOS Operational Amplifier with Miller Compensation

A transistor-level design and simulation of a two-stage CMOS op-amp in LTspice using 180 nm MOSFET models and a 1.8 V supply. With a 0.8 pF Miller compensation capacitor and a 2 pF load, the amplifier achieved **34.12 dB open-loop gain at 10 Hz**, a **26.57 MHz unity-gain frequency**, and an estimated **80.63° phase margin** in simulation.

## Circuit operation

- **Input stage (M9, M10, M3, M4).** M9 and M10 form an NMOS differential pair. A voltage difference between their gates steers current from one branch to the other. The PMOS current mirror formed by M3 and M4 converts this change into a single-ended voltage that drives M6.
- **Output stage (M6, M7).** M6 is a PMOS common-source amplifier with M7 acting as its NMOS current sink. Their shared drain forms the output node, `OUT`.
- **Bias circuit (M8, M5, M7).** A 20 µA reference current through diode-connected M8 establishes `VBIAS`. This voltage biases M5, which supplies the differential pair’s tail current, and M7, which sets the output-stage sink current.
- **Miller compensation (C1).** A 0.8 pF capacitor connects `OUT` to the gate of M6. This shapes the amplifier’s frequency response and helps maintain phase margin when the amplifier is used with negative feedback.

## Simulation results

| Measurement | Test condition | Result |
|---|---|---:|
| DC output voltage | Open loop, both inputs at 1.2 V | 0.939 V |
| Differential-pair branch current | Equal input voltages | 12.33 µA per branch |
| Open-loop voltage gain | 10 Hz | 34.12 dB (50.8 V/V) |
| Unity-gain frequency | First downward crossing of 0 dB | 26.57 MHz |
| Estimated unity-feedback phase margin | Open-loop phase of −99.37° at unity gain | 80.63° |
| Rise time | Voltage follower, 10 mV input step, 10–90% | 11.26 ns |
| Fall time | Voltage follower, 10 mV input step, 90–10% | 11.79 ns |

The design met the **60° minimum phase-margin target**. The measured gain and unity-gain frequency fell below their respective design targets of **60 dB** and **30 MHz**.

## Reproducing the measurements

Open the schematic in LTspice with the `180nm_bulk.pm` model file available at the path specified by the `.include` directive. The transistor instances use the model names `PTM180N` and `PTM180P`.

### 1. DC operating point

Set `VIN1` and `VIN2` to 1.2 V DC, leave the output in open loop, and run `.op`. Check `V(out)`, `Id(M9)`, `Id(M10)`, and `Id(M5)`. The two input branches each carried about 12.33 µA, accounting for the 24.67 µA tail current.

### 2. Open-loop AC response

Keep both inputs at 1.2 V DC. Set the AC magnitude of `VIN2` to 1 and that of `VIN1` to 0. Leave the feedback connection from `OUT` to `VIN1` open. Use the following directives:

    .ac dec 100 10 1G
    .meas AC gain_10Hz FIND V(out)/V(vin2,vin1) AT=10
    .meas AC f_unity WHEN mag(V(out)/V(vin2,vin1))=1 FALL=1

Plot `V(out)/V(vin2,vin1)` to view gain and phase. Read the phase at the measured unity-gain frequency. For this circuit, the phase was −99.37° at 26.57 MHz, giving an estimated phase margin of **180° − 99.37° = 80.63°**.

### 3. Closed-loop step response

Use a separate voltage-follower testbench. Disconnect the independent voltage source from `VIN1`, connect `OUT` directly to `VIN1`, and apply a pulse from 1.20 V to 1.21 V at `VIN2`. Keep the 2 pF output load and run a transient simulation.

Plot `V(vin2)` and `V(out)` together. Measure rise and fall times between 10% and 90% of the **actual output swing**. For this run, the output thresholds were approximately 1.1954 V and 1.2033 V.
