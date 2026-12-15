# Simulation

## Chisel test simulation

FastVDMA can be simulated as a whole, and some of its components can also be tested separately.

The tests require `sbt`, a Java Development Kit and ImageMagick (the `convert` command), which prepares the input images and converts the results to PNG.

The tests are simulated with Verilator, so they also require Verilator 5 together with a C++ compiler and `make`, which Verilator uses to build the simulation model.
To use the Treadle interpreter instead, for example on a machine without Verilator, set the `SIM_BACKEND` variable:

```bash
SIM_BACKEND=treadle make test
```

To simulate the full memory-to-memory design, run:

```bash
make testM2M
```

To run the full stream-to-memory test, run:

```bash
make testS2M
```

The same two transfers can be run with start addresses above 4 GB, using a 64-bit address bus and the high start address registers:

```bash
make testM2M64
make testS2M64
```

To run all four full tests, run:

```bash
make test
```

To run all tests, including the full tests and the component tests, run:

```bash
make testall
```

Each test run generates a `.vcd` file.
The `.vcd` files are placed in separate subdirectories of the `test_run_dir` directory.

The full tests produce `outM2M.png`, `outS2M.png`, `outM2M_64.png` and `outS2M_64.png` in the repository root, demonstrating a 2D transfer with configurable stride.
The resulting image should look similar to:

![Reference image](ref-output.png)

## Renode-Verilator co-simulation

A [Renode script](https://github.com/renode/renode/blob/master/scripts/single-node/zynq_verilated_fastvdma.resc) for FastVDMA is provided for [Renode](https://github.com/renode/renode/tree/master), the open source software development framework.

Using [renode-verilator-integration](https://github.com/antmicro/renode-verilator-integration/tree/master), Renode runs a Verilator simulation of the FastVDMA design and simulates the rest of the system, including booting the Linux kernel, by itself.
You can read more about Renode's co-simulation feature in [this blog post](https://antmicro.com/blog/2021/09/co-simulation-for-zynq-with-renode-and-verilator/).

After loading the [FastVDMA driver](https://github.com/antmicro/linux-xlnx/tree/fastvdma-driver/drivers/dma/fastvdma), the demo performs an image transfer similar to the one in the Chisel test.
The source code of an example driver that uses the FastVDMA driver through DMAEngine, together with the [demo user-space application](https://github.com/antmicro/linux-xlnx/tree/fastvdma-demo/drivers/dma/fastvdma), is also available.