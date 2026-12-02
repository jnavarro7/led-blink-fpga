# led-blink-fpga

SiPEED Tang Nano 9K FPGA LED blink — Hello World example.

Demonstrates basic FPGA development with SiPEED Tang Nano kit using Verilog and Vivado/Qtel workflows.

## Project Overview

This project shows fundamental FPGA concepts:
- Clock generation from input clock
- Counting up to a sequence
- Multiplexed LED control output
- Basic timing and state machines

## System Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Clock      │ →   │  Counter     │ →   │ LED Output │
│    Input     │     │   Upcounter  │     │   Multiplex │
└─────────────┘     └──────────────┘     └─────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| Clock Generator | Divides input clock for proper timing |
| Up Counter | Counts 0 to 51 (64 states) |
| Multiplexer | Routes LEDs to 32-bit output |

## FPGA Configuration

```bash
# Generate bitstream
python gen_bitstream.py -i design.v -o tang.ngf

# Program Tang Nano
python program_tang.py --file tang.nsf
```

### Default Settings

- **Device**: Tang Nano 9K (CE345)
- **Clock Source**: External 20 MHz input
- **Fusion Mode**: Enabled for optimization
- **Reset Timing**: 1ms delay before operation

## Project Files

| File | Purpose |
|------|---------|
| `design.v` | Verilog source code |
| `tang.nsf` | FPGA bitstream |
| `gen_bitstream.py` | Bitstream generation script |
| `program_tang.py` | Programming utility |

## Development Workflow

1. Modify `design.v` as needed
2. Run `gen_bitstream.py` to create `.ngf` file
3. Use `program_tang.py` to flash FPGA
4. Test LED patterns on physical board

### Quick Start

```bash
# Generate new bitstream
python gen_bitstream.py --input design.v --output tang.nsf

# Program the device
python program_tang.py -f tang.nsf
```

## Common Issues

| Issue | Solution |
|-------|----------|
| No LEDs illuminate | Check VCC power and clock input signal |
| Count stuck at one value | Verify counter logic and output mux routing |
| FPGA report errors | Run `vitis` or `gtk` command to debug |
| Bitstream won't program | Ensure `.nsf` file exists with correct format |

## Requirements

- Vivado/Qtel installed (latest version recommended)
- Tang Nano FPGA kit
- Verilog compiler access

## License

MIT License - Free for personal and educational use.

© 2024 SiPEED Development Team