# Overview

FastVDMA is a DMA controller designed with portability and customizability in mind.

## Features

- Interrupts
- 2D transfers with configurable stride
- External frame synchronization inputs

---

## Supported buses

FastVDMA implements several of the most commonly used buses for data transfers and CSR access.

### Data

- AXI4
- AXI-Stream
- Wishbone

### Control

- AXI4-Lite
- Wishbone

See [Configuration](Configuration.md) for how to select the buses.

---

## Top-level interface

The generated `DMATop` module has the following ports, in addition to clock and reset:

| Port       | Direction | Description |
|------------|-----------|-------------|
| `control`  | slave     | CSR bus (AXI4-Lite or Wishbone), see the [register map](RegisterMap.md) |
| `read`     | depends on the bus | Reader bus: AXI4 or Wishbone master, or AXI-Stream slave |
| `write`    | depends on the bus | Writer bus: AXI4 or Wishbone master, or AXI-Stream master |
| `irq_readerDone`, `irq_writerDone` | output | Interrupt lines, high until the interrupt is cleared in the interrupt status register |
| `sync_readerSync`, `sync_writerSync` | input | External synchronization: a rising edge starts a pending transfer, unless synchronization is disabled in the control register |
| `active_readerActive`, `active_writerActive` | output | High while the corresponding frontend is busy (same as the status register bits) |

---

## Performance

FastVDMA performance was tested by transferring an `NxM` data buffer, where `N` is the number of 32-bit words in a row and `M` is the number of rows.

FastVDMA was verified on the `xc7z030fbg676-2` chip, achieving an average throughput of 750 MB/s when clocked at 250 MHz, and an average of 330 MB/s at 100 MHz under the same workload.
Both measurements were taken in a Memory-Stream-Memory configuration using two controllers configured with AXI4 and AXI-Stream buses.
The first controller read data from memory and sent it out via an AXI-Stream interface, while the second one received the stream and wrote the data to a second buffer in memory.

Wishbone and AXI4 buses were connected to a [LiteDRAM](https://github.com/enjoy-digital/litedram) controller providing access to DDR3 memory.

Both buses used a 32-bit data bus to connect to the DDR3 controller.

In both cases, the transferred data consisted of a 4 MB block of randomly generated data, which was verified for transmission errors after each transfer.

---

## Resource usage

The AXI4 → AXI-Stream (MM2S) configuration used 425 slices on the `xc7z030fbg676-2` chip that was used for testing the design.

The AXI-Stream → AXI4 (S2MM) configuration requires 455 slices on the same chip.

Both configurations were instantiated in the same design and connected back to back, which allowed memory-to-memory transfers while still using configurations equipped with AXI-Stream interfaces.