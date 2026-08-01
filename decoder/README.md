# 2-to-4 Decoder using Verilog HDL

## Project Overview

This project implements a **2-to-4 Decoder** using Verilog HDL.

A decoder is a combinational logic circuit that converts an n-bit binary input into one of 2ⁿ unique outputs. In this project, a 2-bit input is decoded into four output lines, with only one output active at a time.

---

## Truth Table

| A | B | Y3 | Y2 | Y1 | Y0 |
|---|---|----|----|----|----|
| 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 |

---

## Files Included

- `decoder.v` – Verilog design file
- `decoder_tb.v` – Testbench
- `simulation_output.txt` – Simulation results
- `waveform.png` – Waveform screenshot

---

## Software Required

- Xilinx Vivado
- ModelSim
- Icarus Verilog
- GTKWave

---

## How to Run

1. Compile the Verilog files.
2. Run the simulation.
3. Observe the waveform.
4. Verify the outputs with the truth table.

---

## Expected Output

```
A=0 B=0 -> Y=0001
A=0 B=1 -> Y=0010
A=1 B=0 -> Y=0100
A=1 B=1 -> Y=1000
```

---

## Applications

- Memory Address Decoding
- Data Routing
- Instruction Decoding
- Digital Systems

---

## Author

Your Name