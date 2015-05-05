# MUSB: MIPS-USB

Implementation of a simplified version of the MIPS32 release 1 processor.

Based on [XUM project](https://github.com/grantea/mips32r1_xum) created by Grant Ayers
for the eXtensible Utah Multicore (XUM) project at the University of Utah.

## Processor Details

-  Single-issue in-order 5-stage pipeline with full forwarding and hazard detection.
-  Harvard architecture, with separate instruction and data ports.
-  A subset of the MIPS32 instruction set. Includes: hardware multiplication, hardware division, MAC/MAS, load
   linked / store conditional.
-  No MMU.
-  No FPU. Only software-base floating point support (toolchain).
-  Multi-cycle Hardware divider (Disabled by default).
-  Hardware multiplier (5-stages pipeline, disabled by default).
-  Hardware is Little-Endian. No support for reverse-endian mode.
-  Coprocessor 0 allows ISA-compliant interrupts, exceptions, and user/kernel modes.
-  No address space verification for the instruction port: Code runs always in kernel mode.
-  Documentation in-source.
-  Vendor-independent code (Core only. The SoC uses Xilinx's DCM).

The project includes the standalone MIPS32 processor, and a basic SoC design with GPIO, UART and hardware bootloader.
Tested in Xilinx Spartan-3 (Digilent) and Spartan-6 (XuLA2-LX25) boards.

## Peripherals

-   GPIO module: 4 x 8-bits module, with edge detection (interrupt).
-   UART module: 115200 baud, 8-N-1.
-   BRAM internal memory.
-   Reset generator.
-   Clock manager.


## Getting Started

This repository provides all you need to simulate and synthesize the processor:

-   Standalone processor.
-   Hardware bootloader, using UART
-   Internal memory using BRAM (Vendor-independent code).
-   Scripts to simulate the processor and other modules.

## Software Details

-  Software toolchain based on Mentor Graphics Sourcery CodeBench Lite for MIPS ELF (easy way).
-  A simple IDE (MIPS-IDE), written in C++, using Qt and QScintilla, for Windows, Linux and Mac.
-  Demos written in assembly.

## Directory Layout

```
MUSB
├── Documentation/
│   ├── MIPS/               : Processor documentation.
│   ├── MUSB/               : System implementation.
│   └── README.md
├── Hardware/
│   ├── bit/                : The SoC binary images to be downloaded into the FPGA.
│   ├── core/               : Verilog files for the core.
│   ├── include/            : Opcodes and processor configuration.
│   ├── musbsoc/            : Opcodes and processor configuration.
│   ├── ram/                : Internal block RAM for synthesis and simulation.
│   ├── ucf/                : User Contraints Files.
│   └── README.md
├── Simulation/
│   ├── inputs/             : Demos written in assembly
│   ├── run/                : Scripts to simulate the project using Icarus Verilog
│   ├── testbench/          : Verilog tests
│   └── README.md
├── Software/
│   ├── IDE/                : The MIPS IDE source files.
│   ├── Lib/                : Support libraries.
│   └── Toolchain\          : MIPS cross-compile toolchain.
├── MITlicense.md
└── README.md
```

## License

Copyright (c) 2014 Angel Terrones (<aterrones@usb.ve>).

Release under the [MIT License](MITlicense.md).


[1]: http://iverilog.icarus.com
