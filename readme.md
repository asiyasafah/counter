# 4-Bit Counter using Verilog HDL

## Project Overview
This project implements a 4-bit synchronous binary counter using Verilog HDL. The counter increments its value on every positive edge of the clock signal and resets to 0 when the reset signal is asserted.

## Objective
- Design a 4-bit synchronous counter.
- Simulate the design using Verilog.
- Verify the output using GTKWave.

## Tools Used
- Verilog HDL
- Icarus Verilog
- GTKWave
- GitHub

## Project Files
- counter.v
- counter_tb.v
- counter.vcd
- waveform.png

## Simulation Steps

Compile:

```bash
iverilog -o counter counter.v counter_tb.v
```

Run:

```bash
vvp counter
```

Open Waveform:

```bash
gtkwave counter.vcd
```

## Expected Output

The counter counts in binary as follows:

```
0000
0001
0010
0011
0100
...
1111
0000
```

## Result

The 4-bit synchronous counter was successfully designed and simulated. The waveform confirms that the counter increments correctly on each positive edge of the clock and resets properly.
