# Register map

## Register table

The current register layout is shown in the table below:

|Address | Role |
|--------|----------------------------|
|`0x00` |[Control register](#control-register-0x00) |
|`0x04` |[Status register](#status-register-0x04) |
|`0x08` |[Interrupt mask register](#interrupt-mask-register-0x08) |
|`0x0c` |[Interrupt status register](#interrupt-status-register-0x0c) |
|`0x10` |[Reader start address](#reader-start-address-0x10) |
|`0x14` |[Reader line length](#reader-line-length-0x14) |
|`0x18` |[Reader line count](#reader-line-count-0x18) |
|`0x1c` |[Reader stride between lines](#reader-stride-between-lines-0x1c) |
|`0x20` |[Writer start address](#writer-start-address-0x20) |
|`0x24` |[Writer line length](#writer-line-length-0x24) |
|`0x28` |[Writer line count](#writer-line-count-0x28)|
|`0x2c` |[Writer stride between lines](#writer-stride-between-lines-0x2c) |
|`0x30` |[Version register](#version-register-0x30) |
|`0x34` |[Configuration register](#configuration-register-0x34) |
|`0x38` |[Reader start address, high word](#reader-start-address-high-word-0x38) |
|`0x3c` |[Writer start address, high word](#writer-start-address-high-word-0x3c) |

## Detailed register description

### Control register (0x00)

|Bit |Name                |Description                                                                                         |
|----|--------------------|----------------------------------------------------------------------------------------------------|
|0   |Writer start        |Write `1` to start the write frontend. Unless writer loop mode is enabled, this bit is cleared to `0` automatically when the transfer starts |
|1   |Reader start        |Write `1` to start the read frontend. Unless reader loop mode is enabled, this bit is cleared to `0` automatically when the transfer starts  |
|2   |Writer sync disable |Write `1` to start the writer without waiting for external writer synchronization (a rising edge on `writerSync`)      |
|3   |Reader sync disable |Write `1` to start the reader without waiting for external reader synchronization (a rising edge on `readerSync`)      |
|4   |Writer loop mode    |Write `1` to automatically start the next write frontend transfer after finishing the current one       |
|5   |Reader loop mode    |Write `1` to automatically start the next read frontend transfer after finishing the current one        |
|6-31|-                   |Unused                                                                                              |

---

### Status register (0x04)

|Bit |Name           |Description                                                |
|----|---------------|-----------------------------------------------------------|
|0   |Writer busy    |Reads as `1` while the write frontend is busy transferring data |
|1   |Reader busy    |Reads as `1` while the read frontend is busy transferring data  |
|2-31|-              |Unused                                                     |

The same information is available outside the core on the `readerActive` and `writerActive` outputs.

---

### Interrupt mask register (0x08)

|Bit |Name        |Description                             |
|----|------------|----------------------------------------|
|0   |Writer mask |Write `1` to enable the writer interrupt    |
|1   |Reader mask |Write `1` to enable the reader interrupt    |
|2-31|-           |Unused                                  |

---

### Interrupt status register (0x0c)

|Bit |Name             |Description                                                                     |
|----|-----------------|--------------------------------------------------------------------------------|
|0   |Writer interrupt |Reads as `1` if the writer interrupt has occurred; write `1` to clear it |
|1   |Reader interrupt |Reads as `1` if the reader interrupt has occurred; write `1` to clear it |
|2-31|-                |Unused                                                                          |

An interrupt is raised when the corresponding frontend finishes a transfer (its busy bit falls) while the interrupt is enabled in the mask register.
The bits of this register drive the `writerDone` and `readerDone` interrupt outputs directly, so the outputs stay high until the interrupt is cleared.

---

### Reader start address (0x10)

|Bit |Name          |Description                                                                |
|----|--------------|---------------------------------------------------------------------------|
|0-31|Start address |Lower 32 bits of the reader start address (set to `0` if the reader frontend is a stream interface) |

---

### Reader line length (0x14)

|Bit |Name        |Description                                              |
|----|------------|---------------------------------------------------------|
|0-31|Line length |Reader line length, in data words (reader data bus widths). Must not be `0` |

---

### Reader line count (0x18)

|Bit |Name       |Description       |
|----|-----------|------------------|
|0-31|Line count |Number of lines to read. Must not be `0`: the counter wraps around and the transfer does not end |

---

### Reader stride between lines (0x1c)

|Bit |Name   |Description                                                         |
|----|-------|--------------------------------------------------------------------|
|0-31|Stride |Gap between the end of one line and the start of the next, in data words (reader data bus widths) |

---

### Writer start address (0x20)

|Bit |Name          |Description                                                                |
|----|--------------|---------------------------------------------------------------------------|
|0-31|Start address |Lower 32 bits of the writer start address (set to `0` if the writer frontend is a stream interface) |

---

### Writer line length (0x24)

|Bit |Name        |Description                                              |
|----|------------|---------------------------------------------------------|
|0-31|Line length |Writer line length, in data words (writer data bus widths). Must not be `0` |

---

### Writer line count (0x28)

|Bit |Name       |Description       |
|----|-----------|------------------|
|0-31|Line count |Number of lines to write. Must not be `0`|

---

### Writer stride between lines (0x2c)

|Bit |Name   |Description                                                         |
|----|-------|--------------------------------------------------------------------|
|0-31|Stride |Gap between the end of one line and the start of the next, in data words (writer data bus widths) |

---

### Version register (0x30)

|Bit |Name             |Description                |
|----|-----------------|---------------------------|
|0-31|Version register |FastVDMA version (read-only) |

The value is taken at generation time from the latest git tag (the `TAG` variable set by the Makefile).
If no tag is available, the register reads as `0`.

---

### Configuration register (0x34)

|Bit  |Name     |Description                          |
|-----|---------|-------------------------------------|
|0-3  |Writer   |Writer bus type (read-only)          |
|4-7  |Control  |Control bus type (read-only)         |
|8-11 |Reader   |Reader bus type (read-only)          |
|12-31|-        |Unused                               |

Bus types are encoded as follows: `0` – AXI4, `1` – AXI4-Lite, `2` – AXI-Stream, `3` – Wishbone, `4` – Pipelined Wishbone.
For example, the `AXIS_AXIL_AXI` configuration reads as `0x210`.

---

### Reader start address, high word (0x38)

|Bit |Name               |Description                                                |
|----|-------------------|-----------------------------------------------------------|
|0-31|Start address high |Upper 32 bits of the reader start address. Only used when `addrWidth` is larger than 32 |

---

### Writer start address, high word (0x3c)

|Bit |Name               |Description                                                |
|----|-------------------|-----------------------------------------------------------|
|0-31|Start address high |Upper 32 bits of the writer start address. Only used when `addrWidth` is larger than 32 |

---

You can also check [WorkerCSRWrapper](https://github.com/antmicro/fastvdma/blob/main/src/main/scala/DMAController/Worker/WorkerCSRWrapper.scala) for the implementation details on how the CSRs are attached to the DMA logic.