# Bibhav Jha

I build RISC-V processors and GPUs in Verilog and SystemVerilog. I study Electronics, Communication and Information Engineering at Pulchowk Campus in Nepal. My FPGA projects explore where a processor spends its cycles, from pipeline stalls to copies between memories.

[Portfolio](https://bibhavjha1129.com.np/) · [LinkedIn](https://www.linkedin.com/in/bibhav-jha-9a84b8210/)

## When does it help a CPU and GPU to share SRAM?

I built a five-stage RISC-V CPU and a 16-lane GPU around 16 KiB of SRAM. The CPU writes the inputs into shared memory and launches the GPU. The GPU reads those inputs and writes its results back into the same SRAM for the CPU to read.

[![The RISC-V CPU and 16-lane GPU send memory requests through an arbiter to 16 shared SRAM banks.](https://raw.githubusercontent.com/dragonlord1129/Unified-memory-architecture/main/research/bank_study/figures/architecture.png)](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/bank_study/figures/architecture.svg)

For one 16 × 16 matrix multiplication, shared SRAM took **4,267 cycles** against **5,869 cycles** with serialized DMA. Both systems used the same status polling. Sharing saved 1,602 cycles by avoiding two transfers. When I reused the buffers for 32 launches, the total saving was still 1,602 cycles.

[![Global UMA speedup over Split+DMA across five cases. Stride-2 reaches 5.914× during execution and 1.171× including setup and readback.](https://raw.githubusercontent.com/dragonlord1129/Unified-memory-architecture/main/results/benchmarks/uma-vs-dma.png)](https://github.com/dragonlord1129/Unified-memory-architecture#matched-rtl-benchmarks)

The timing window matters. For 512 stride-2 updates, the **5.914×** execution speedup fell to **1.171×** when I counted initialization and checked every result on the CPU. The [22 paired comparisons](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/results/benchmarks/comparison.csv) cover both intervals.

On the Kria K24, **all four 100 MHz routes** passed post-route maximum-delay simulation with **16/16 addition results and zero timing violations**. Global and bank-aware UMA each took 60 cycles. Both DMA builds took 219. Bank-aware arbitration cost 88 extra LUTs over Global and also passed at **157.978 MHz** in the [timing sweep](https://github.com/dragonlord1129/Unified-memory-architecture#kria-k24-timing-and-readback). These are simulation results. Board testing remains open.

[Read the earlier bank arbitration and DMA study](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/bank_study/README.md) · [Follow the architecture in 21 diagrams](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/report/architecture/README.md) · [Explore the RTL and firmware](https://github.com/dragonlord1129/Unified-memory-architecture)

## Explore the hardware

| Project | What you’ll find |
| --- | --- |
| [RISC-V pipeline core](https://github.com/dragonlord1129/RISC-V-Pipeline-Core) | How a five-stage pipeline handles data hazards, forwarding and branches. |
| [SIMT GPU](https://github.com/dragonlord1129/GPU) | How four warps share 16 lanes, schedule instructions and coalesce memory accesses. |
| [EEG acquisition](https://github.com/dragonlord1129/EEG_FPGA) | Analog signal filtering and an I²C interface to the Pmod AD2 converter. |
| [Neural network hardware](https://github.com/dragonlord1129/NN_on_FPGA) | A Verilog neuron module for FPGA experiments. |
| [Digital logic](https://github.com/dragonlord1129/Digital_logic-Verilog) | Smaller Verilog designs, including an 8-bit ALU and round-robin logic. |

**Tools I use** · Vivado, Vitis HLS, Icarus Verilog, GTKWave, PYNQ, C/C++ and Python
