# Bibhav Jha

I build RISC-V processors and GPUs in Verilog and SystemVerilog. I study Electronics, Communication and Information Engineering at Pulchowk Campus in Nepal. My FPGA projects explore where a processor spends its cycles, from pipeline stalls to copies between memories.

[Portfolio](https://bibhavjha1129.com.np/) · [LinkedIn](https://www.linkedin.com/in/bibhav-jha-9a84b8210/)

## When does it help a CPU and GPU to share SRAM?

I built a five-stage RISC-V CPU and a 16-lane GPU around 16 KiB of SRAM. The CPU writes the inputs into shared memory and launches the GPU. The GPU reads those inputs and writes its results back into the same SRAM for the CPU to read.

[![The RISC-V CPU and 16-lane GPU send memory requests through an arbiter to 16 shared SRAM banks.](https://raw.githubusercontent.com/dragonlord1129/Unified-memory-architecture/main/research/bank_study/figures/architecture.png)](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/bank_study/figures/architecture.svg)

To measure the cost of moving data, I ran the same 16 × 16 matrix multiplication three ways. In each simulation, the CPU polled a status register and timing ended once the result was available to the host.

| How the CPU and GPU exchange data | Cycles to finish |
| --- | ---: |
| CPU copies buffers between private memories | 13,494 |
| A 32-bit DMA engine copies the buffers | 5,869 |
| CPU and GPU access the same SRAM | **4,267** |

All three shared-memory controllers tied when the CPU only polled status. When I added concurrent CPU reads to scratch bank 7, the controller that could serve the CPU and GPU on different banks in the same cycle finished in **4,441 cycles**, versus **5,301** with one request at a time. That flexibility cost **486 extra LUTs** on the routed Kria K24 addition build.

[![Comparison of host polling and concurrent memory requests across the shared SRAM controllers.](https://raw.githubusercontent.com/dragonlord1129/Unified-memory-architecture/main/research/bank_study/figures/polling-contention.png)](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/bank_study/README.md)

[Read the bank arbitration and DMA study](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/bank_study/README.md) · [Follow the architecture in 21 diagrams](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/report/architecture/README.md) · [Explore the RTL and firmware](https://github.com/dragonlord1129/Unified-memory-architecture)

## Explore the hardware

| Project | What you’ll find |
| --- | --- |
| [RISC-V pipeline core](https://github.com/dragonlord1129/RISC-V-Pipeline-Core) | How a five-stage pipeline handles data hazards, forwarding and branches. |
| [SIMT GPU](https://github.com/dragonlord1129/GPU) | How four warps share 16 lanes, schedule instructions and coalesce memory accesses. |
| [EEG acquisition](https://github.com/dragonlord1129/EEG_FPGA) | Analog signal filtering and an I²C interface to the Pmod AD2 converter. |
| [Neural network hardware](https://github.com/dragonlord1129/NN_on_FPGA) | A Verilog neuron module for FPGA experiments. |
| [Digital logic](https://github.com/dragonlord1129/Digital_logic-Verilog) | Smaller Verilog designs, including an 8-bit ALU and round-robin logic. |

**Tools I use** · Vivado, Vitis HLS, Icarus Verilog, GTKWave, PYNQ, C/C++ and Python
