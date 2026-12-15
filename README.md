Fast Versatile DMA
==================

Copyright (c) 2019-2026 [Antmicro](https://www.antmicro.com)

Overview
--------

FastVDMA is a DMA controller designed with portability and customizability in mind.

[FastVDMA documentation](https://antmicro.github.io/fastvdma/).

Supported features
------------------

- Interrupts
- 2D transfers with configurable stride
- External frame synchronization inputs

Supported buses
---------------

- Data
  - AXI4
  - AXI-Stream
  - Wishbone
- Control
  - AXI4-Lite
  - Wishbone

Dependencies
------------

Because the controller is written in Chisel, it requires `sbt` and a Java Development Kit (project uses OpenJDK 21).
Follow `sbt` [download instructions](https://www.scala-sbt.org/download/).

The tests additionally require ImageMagick (the `convert` command), as well as Verilator 5, a C++ compiler and `make` for the default Verilator simulation backend (see [Simulation](docs/Simulation.md) for running the tests without Verilator).

Simulation
----------

FastVDMA can be simulated as a whole but certain components can be tested separately.

To simulate the full memory-to-memory design, run:

`make testM2M`

To run the full stream-to-memory test, run:

`make testS2M`

`make test` runs both of them, together with their variants using 64-bit start addresses (`make testM2M64` and `make testS2M64`).
`make testall` runs all tests, including the component tests.

Each test run generates a `.vcd` file.
The `.vcd` files are placed in separate subdirectories of the `test_run_dir` directory.

The full tests generate `outM2M.png` and `outS2M.png` files in the repository root, demonstrating a 2D transfer with configurable stride. The resulting image should look similar to:

![Reference image](docs/ref-output.png)

Synthesis
---------

To generate a synthesizable SystemVerilog file with the default configuration, run:

`make verilog`

To use a custom configuration file, run:

`make CONFIG_FILE=<path_to_json_file> verilog`

The generated file is named `DMATop<configuration>.sv`, where `<configuration>` is the bus configuration of the DMA, for example `DMATopAXI_AXIL_AXI.sv`. The top-level module is named the same way.
See [docs/Configuration.md](docs/Configuration.md) for how to write a configuration file, and [docs/RegisterMap.md](docs/RegisterMap.md) for the register map.

Source code structure
---------------------

- [src/main/scala/DMAController](src/main/scala/DMAController) contains the sources of the DMA controller
  - [Bus](src/main/scala/DMAController/Bus) contains definitions of the bus bundles
  - [CSR](src/main/scala/DMAController/CSR) contains the code handling the configuration registers
  - [Frontend](src/main/scala/DMAController/Frontend) contains the modules handling the various bus types
  - [Worker](src/main/scala/DMAController/Worker) contains the generic code controlling the DMA behavior
- [src/test/scala/DMAController](src/test/scala/DMAController) contains the tests
  - [Bfm](src/test/scala/DMAController/Bfm) contains the bus functional models used in the full configuration tests
  - [Frontend](src/test/scala/DMAController/Frontend) contains the tests of the bus frontends
  - [Worker](src/test/scala/DMAController/Worker) contains the tests of the generic part of the DMA