# Two-Stage CMOS Op-Amp with Miller Compensation

I built this op-amp in LTspice to learn how to check transistor bias, measure open-loop gain, and test an amplifier with feedback. The circuit uses 180 nm MOSFET models, a 1.8 V supply, and a 2 pF output load.

## How the circuit works

The first stage compares the voltages at `VIN1` and `VIN2`. M9 and M10 form the NMOS differential pair. When both inputs are equal, the pair shares the tail current equally. A small voltage difference steers more current through one branch. M3 and M4 form a PMOS current-mirror load, producing a single-ended signal at the gate of M6.

M6 is the common-source second stage. It drives `OUT`, with M7 acting as its current sink. A 20 µA reference current through M8 sets the bias voltage for M5 and M7. M5 controls the tail current of the input pair.

The 0.8 pF Miller capacitor connects the output of M6 back to its gate. It shapes the amplifier’s frequency response. I checked the resulting phase margin with the 2 pF load connected.

## Simulation results

| Measurement | Test condition | Result |
|---|---|---:|
| Open-loop output voltage | Both inputs at 1.2 V DC | 0.939 V |
| Input branch current | Equal input voltages | 12.33 µA per branch |
| Open-loop gain | 10 Hz | 34.12 dB (50.8 V/V) |
| Unity-gain frequency | First downward 0 dB crossing | 26.57 MHz |
| Estimated phase margin | Phase at the unity-gain frequency | 80.63° |
| Rise time | 10 mV input step, voltage follower | 11.26 ns |
| Fall time | 10 mV input step, voltage follower | 11.79 ns |

## What I checked in LTspice

### DC operating point

I set both inputs to 1.2 V and ran `.op` before measuring gain. Checking the drain, source, and bulk connections in the netlist helped me catch reversed transistor connections. After correcting them, M9 and M10 each carried 12.33 µA, accounting for the 24.67 µA tail current through M5. The output settled at 0.939 V with the feedback loop open.

### Open-loop frequency response

I kept both inputs at 1.2 V DC, set the AC magnitude of `VIN2` to 1, and left the AC magnitude of `VIN1` at zero. I used these directives to sweep the frequency and read the gain directly from the simulation log:

    .ac dec 100 10 1G
    .meas AC gain_10Hz FIND V(out)/V(vin2,vin1) AT=10
    .meas AC f_unity WHEN mag(V(out)/V(vin2,vin1))=1 FALL=1

The gain was 50.8 V/V at 10 Hz and fell to 1 V/V at 26.57 MHz. At that crossing, the phase was −99.37°, giving an estimated phase margin of 180° − 99.37° = 80.63°.

### Voltage-follower step response

For the transient test, I disconnected the voltage source from `VIN1` and connected `OUT` to `VIN1` to close the feedback loop. I then applied a pulse from 1.20 V to 1.21 V at `VIN2` and plotted the input and output together.

The output moved from about 1.1944 V to 1.2043 V. It followed almost all of the 10 mV input change, with a steady difference of roughly 6 mV between input and output. I used the output waveform’s own 10% and 90% levels to measure rise and fall time.

## Design targets

The circuit met the 60° minimum phase-margin target with the specified 2 pF load. The simulated gain was 34.12 dB against a 60 dB target, and the unity-gain frequency was 26.57 MHz against a 30 MHz target.

To run the schematic, place `180nm_bulk.pm` in the same folder as the LTspice `.asc` file. The NMOS and PMOS devices use the model names `PTM180N` and `PTM180P`.
