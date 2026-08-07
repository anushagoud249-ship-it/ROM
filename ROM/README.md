# Verilog ROM Design

## Overview
This project implements a Read-Only Memory (ROM) module in Verilog HDL. The ROM stores predefined data values and outputs data based on the input address.

## Features
- Parameterized ROM size
- Combinational read operation
- Synthesizable Verilog code
- Testbench included
- Simulation waveform provided

## Directory Structure

```
ROM-Verilog/
│── src/
│   └── rom.v
│── tb/
│   └── rom_tb.v
│── simulation/
│   ├── rom_waveform.png
│   ├── rom_output.txt
│   └── rom.vcd
```

## ROM Specification

| Parameter | Value |
|-----------|-------|
| Address Width | 4 bits |
| Data Width | 8 bits |
| Memory Depth | 16 Locations |

## Verilog Module

Location:

```
src/rom.v
```

## Testbench

Location:

```
tb/rom_tb.v
```

The testbench:
- Generates all addresses.
- Displays ROM contents.
- Creates waveform (.vcd).

## Simulation

Run using Icarus Verilog

```bash
iverilog -o rom src/rom.v tb/rom_tb.v
vvp rom
gtkwave rom.vcd
```

## Sample Output

```
Address = 0 Data = 11
Address = 1 Data = 22
Address = 2 Data = 33
...
Address = 15 Data = FF
```

## Waveform

Add the waveform screenshot here.

```
simulation/rom_waveform.png
```

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave

## Author
