# Two-Stage CMOS Op-Amp with Miller Compensation

I designed and simulated a two-stage CMOS op-amp in LTspice using 180 nm MOSFET models and a 1.8 V supply. I tested it in two configurations: open loop to measure gain and phase, and as a voltage follower to measure its response to a small input step.

## Circuit

M9 and M10 form the differential input pair. M3 and M4 form the PMOS current mirror that converts the difference in the two branch currents into a voltage at the gate of M6. M6 drives the output, with M7 acting as its current sink.

A 20 µA reference sets the bias voltage through M8. With both inputs at 1.2 V, the simulated tail current through M5 was 24.67 µA, shared equally between the two input branches. The output settled at 0.939 V with the feedback loop open.

## Results

The circuit used a 0.8 pF Miller capacitor between the gate and drain of M6 and a 2 pF load at the output.

| Measurement | LTspice result |
|---|---:|
| Open-loop gain at 10 Hz | 34.12 dB |
| Unity-gain frequency | 26.57 MHz |
| Estimated phase margin | 80.63° |
| Rise time for a 10 mV input step | 11.26 ns |
| Fall time for a 10 mV input step | 11.79 ns |

The phase margin exceeded the 60° target. Open-loop gain and unity-gain frequency fell below the original targets of 60 dB and 30 MHz.

## Running the simulations

Place `180nm_bulk.pm` alongside the schematic so LTspice can load the `PTM180N` and `PTM180P` models.

1. **DC bias:** Set both inputs to 1.2 V and run `.op`. Check `Id(M9)` and `Id(M10)` to see how the tail current splits.
2. **Open-loop response:** Set the AC magnitude of `VIN2` to 1 and `VIN1` to 0. Run `.ac dec 100 10 1G` and plot `V(out)/V(vin2,vin1)`. At the 0 dB crossing, the phase was −99.37°, giving a phase margin of 80.63°.
3. **Step response:** Disconnect the voltage source from `VIN1` and connect `VIN1` to `OUT` for unity feedback. Apply a 1.20 V to 1.21 V pulse at `VIN2`. Measure rise and fall times between 10% and 90% of the output swing.
