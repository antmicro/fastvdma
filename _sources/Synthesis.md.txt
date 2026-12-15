# Synthesis

## Requirements

Generating the core requires `sbt` and a Java Development Kit.
Follow `sbt` [download instructions](https://www.scala-sbt.org/download/), sbt downloads the matching Scala and Chisel versions automatically.

## Generating the core

To generate a synthesizable SystemVerilog file with the default configuration, run:

```bash
make verilog
```

To use a custom configuration file (see [Configuration](Configuration.md)), run:

```bash
make CONFIG_FILE=<path_to_json_file> verilog
```

The generated file is placed in the repository root and named `DMATop<configuration>.sv`, where `<configuration>` is the bus configuration of the DMA, for example `DMATopAXI_AXIL_AXI.sv`.
The top-level module is named the same way (`DMATopAXI_AXIL_AXI`), and all submodules carry the same suffix, so cores with different configurations can be used in one design.