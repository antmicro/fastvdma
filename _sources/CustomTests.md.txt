# Writing custom tests

To reuse the provided image transfer test with your own bus configuration, write a test harness similar to [DMAFullMem](https://github.com/antmicro/fastvdma/blob/main/src/test/scala/DMAController/DMAFullMem.scala) or [DMAFullStream](https://github.com/antmicro/fastvdma/blob/main/src/test/scala/DMAController/DMAFullStream.scala).
The harness extends the `DMAFull` class and provides three bus functional models (BFMs): `control`, `reader` and `writer`.

What you need to change is:

- The type of the buses in the `io` field, according to the chosen configuration.
  Example for the `AXIS_AXIL_AXI` bus configuration:

  ```scala
  val io = dut.io.asInstanceOf[Bundle{
                                val control: AXI4Lite
                                val read: AXIStream
                                val write: AXI4
                                val irq: InterruptBundle
                                val sync: SyncBundle}]
  ```

- The BFMs that match these buses:

  ```scala
  val control = new AxiLiteMasterBfm(io.control, peek[Bits], poke[Bits], println)
  val reader = new AxiStreamMasterBfm(io.read, width * height, peek[Bits], poke[Bits], println)
  val writer = new Axi4MemoryBfm(io.write, writerBase, width * height, peek[Bits], poke[Bits], println)
  ```

  The available BFMs are in the [Bfm](https://github.com/antmicro/fastvdma/tree/main/src/test/scala/DMAController/Bfm) directory.
  Currently, BFMs exist for AXI4 (`Axi4MemoryBfm`), AXI4-Lite (`AxiLiteMasterBfm`) and AXI-Stream (`AxiStreamMasterBfm`, `AxiStreamSlaveBfm`); Wishbone configurations require writing new BFMs.

A complete harness for the `AXIS_AXIL_AXI` configuration looks as follows:

```scala
package DMAController

import DMAController.Bfm.{AxiLiteMasterBfm, AxiStreamMasterBfm, Axi4MemoryBfm}
import DMAController.Bus.{AXI4Lite, AXIStream, AXI4}
import DMAController.Worker.{InterruptBundle, SyncBundle}
import chisel3.{Bits, Bundle}

class MyDMAFull(dut: DMATop, writerBase: Long = 0L) extends DMAFull(dut, writerBase = writerBase) {
  val width = 256
  val height = 256
  val io = dut.io.asInstanceOf[Bundle{
                                val control: AXI4Lite
                                val read: AXIStream
                                val write: AXI4
                                val irq: InterruptBundle
                                val sync: SyncBundle}]

  val control = new AxiLiteMasterBfm(io.control, peek[Bits], poke[Bits], println)
  val reader = new AxiStreamMasterBfm(io.read, width * height, peek[Bits], poke[Bits], println)
  val writer = new Axi4MemoryBfm(io.write, writerBase, width * height, peek[Bits], poke[Bits], println)
}
```

Lastly, add an entry in [ControllerSpec](https://github.com/antmicro/fastvdma/blob/main/src/test/scala/DMAController/ControllerSpec.scala) (or write your own tester):

```scala
val myConfiguration = new DMAConfig("AXIS_AXIL_AXI")
it should "perform image transfer with my custom configuration" in {
  test(new DMATop()(myConfiguration))
    .withAnnotations(TestBackend.annotations)
    .runPeekPoke(dut =>
      new ImageTransfer(dut, new MyDMAFull(dut))(myConfiguration)
    )
}
```

`TestBackend.annotations` selects the simulator (Verilator by default, see [Simulation](Simulation.md)).

The test reads the input images `img0.rgba` and `img1.rgba` from the repository root.
Create them with `make testsetup` before running the test, for example with:

```bash
make testsetup
sbt 'Test / testOnly *ControllerSpec -- -z "my custom configuration"'
```

After a successful test, the image `out<configuration>.rgba` is produced in the repository root, where `<configuration>` is the DMA bus configuration.