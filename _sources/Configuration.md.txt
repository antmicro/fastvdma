# Configuration

## Configuration example

FastVDMA is configured with a JSON file.
Here is an example of FastVDMA configured to read from an AXI-Stream interface and write to memory over an AXI4 interface:

```json
{
    "configuration": "AXIS_AXIL_AXI",
    "addrWidth": 32,
    "readDataWidth": 32,
    "writeDataWidth": 32,
    "readMaxBurst": 0,
    "writeMaxBurst": 16,
    "reader4KBarrier": false,
    "writer4KBarrier": false,
    "controlDataWidth": 32,
    "controlAddrWidth": 32,
    "controlRegCount": 16,
    "fifoDepth": 512
}
```

:::{info}
All of the above parameters have to be specified to generate FastVDMA core.
:::

To build a FastVDMA core with a custom configuration, pass the path to your configuration file in the `CONFIG_FILE` variable:

```bash
make CONFIG_FILE=<path_to_json_file> verilog
```

If `CONFIG_FILE` is not given, the core is generated with the default values of the [`DMAConfig`](https://github.com/antmicro/fastvdma/blob/main/src/main/scala/DMAController/DMAConfig.scala).

## Configuration parameters

### configuration

This field specifies the FastVDMA bus configuration.
It is a string in the format:

```
BUSIN_BUSCSR_BUSOUT
```

where `BUSIN` (the reader) and `BUSOUT` (the writer) are the data transferring buses and `BUSCSR` is the bus used to access the control and status registers.

The following bus types are available:

| Name   | Bus                          | Can be used as      |
|--------|------------------------------|---------------------|
| `AXI`  | AXI4                         | reader, writer      |
| `AXIS` | AXI-Stream                   | reader, writer      |
| `WB`   | Wishbone Classic             | reader, writer, CSR |
| `PWB`  | Wishbone Classic Pipelined   | reader, writer      |
| `AXIL` | AXI4-Lite                    | CSR                 |

The list of supported configurations is available in the [DMAConfig](https://github.com/antmicro/fastvdma/blob/main/src/main/scala/DMAController/DMAConfig.scala) file.

---

### addrWidth

This field specifies the address width of the data transferring buses.

Widths above 32 bits are supported.
In that case, the upper 32 bits of the start addresses are set in the `ReaderStartAddrHigh` and `WriterStartAddrHigh` registers (see the [register map](RegisterMap.md)).

---

### readDataWidth

This field specifies the data width of the `BUSIN` bus.

---

### writeDataWidth

This field specifies the data width of the `BUSOUT` bus.

:::{warning}
`readDataWidth` and `writeDataWidth` must be equal.
:::

---

### readMaxBurst

This field specifies the maximum burst length on the `BUSIN` bus, that is, the maximum number of data words (bus-width transfers) in a single transaction.
Line transfers longer than this are split into several transactions.

Setting it to `0` disables splitting: every line is transferred in a single transaction regardless of its length.
Use `0` for stream interfaces.

---

### writeMaxBurst

This field specifies the maximum burst length on the `BUSOUT` bus, that is, the maximum number of data words (bus-width transfers) in a single transaction.
Line transfers longer than this are split into several transactions.

Setting it to `0` disables splitting: every line is transferred in a single transaction regardless of its length.
Use `0` for stream interfaces.

---

### reader4KBarrier

Set this field to `true` to allow a single `BUSIN` transaction to cross a 4 KB (4096-byte) address boundary, or to `false` to split transactions at 4 KB boundaries.

This field only has an effect when `readMaxBurst` is not `0`.

---

### writer4KBarrier

Set this field to `true` to allow a single `BUSOUT` transaction to cross a 4 KB (4096-byte) address boundary, or to `false` to split transactions at 4 KB boundaries.

This field only has an effect when `writeMaxBurst` is not `0`.

---

### controlDataWidth

This field specifies the data width of the `BUSCSR` bus.

---

### controlAddrWidth

This field specifies the address width of the `BUSCSR`.

---

### controlRegCount

This field specifies the number of registers handled by the `BUSCSR` bus.

---

### fifoDepth

This field specifies the depth of the FIFO placed between the `BUSIN` and `BUSOUT` interfaces.
Setting it to `0` removes the FIFO and connects the reader directly to the writer.