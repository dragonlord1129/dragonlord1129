# Bibhav Jha

I build RISC-V processors and GPUs in Verilog and SystemVerilog. I study Electronics, Communication and Information Engineering at Pulchowk Campus in Nepal. My FPGA projects explore where a processor spends its cycles, from pipeline stalls to copies between memories.

[Portfolio](https://bibhavjha1129.com.np/) · [LinkedIn](https://www.linkedin.com/in/bibhav-jha-9a84b8210/)

## When does it help a CPU and GPU to share SRAM?

I built a five-stage RISC-V CPU and a 16-lane GPU around 16 KiB of SRAM. The CPU writes the inputs into shared memory and launches the GPU. The GPU reads those inputs and writes its results back into the same SRAM for the CPU to read.

[![The RISC-V CPU and 16-lane GPU send memory requests through an arbiter to 16 shared SRAM banks.](https://raw.githubusercontent.com/dragonlord1129/Unified-memory-architecture/main/research/bank_study/figures/architecture.png)](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/bank_study/figures/architecture.svg)

I tested shared SRAM against two private 8 KiB memories with overlapping DMA on an **AMD Kria KD240**. Sharing avoids the initial copy. When successive GPU launches reuse the buffers, private memory ports can reduce contention enough to pay back that cost.

For mixed arithmetic, **one more launch changed which design finished first**. The table shows firmware cycles measured on the board with the same inputs.

| Dependent launches | Shared SRAM | Split memory with overlapping DMA |
| --- | ---: | ---: |
| 11 | **21,067** | 21,140 |
| 12 | 22,983 | **22,592** |

[![KD240 firmware cycles, DMA minus shared SRAM. DMA becomes faster at 12 launches for mixed arithmetic, 20 for matrix multiplication and 23 for paced matrix multiplication.](assets/kd240-crossover.png)](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/results/cal/revalidation/KD240_Results.ipynb)

The crossover depended on the workload. For matrix multiplication, DMA first pulled ahead between 19 and 20 launches. For paced matrix multiplication, it happened between 22 and 23. Across **12 FPGA images and 1,440 hardware batches**, I checked **737,280 output words** with zero mismatches. [Board results and captures](https://github.com/dragonlord1129/Unified-memory-architecture/tree/main/results/cal/revalidation) · [Executed PYNQ notebook](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/results/cal/revalidation/KD240_Results.ipynb)

I also timed complete optical frames. Grouping tiles that share input windows cut median shared-memory latency from **297.64 to 152.00 ms** across 24 paired inputs. Grouped DMA took **155.87 ms**, and NumPy on the board’s ARM processor was fastest at **5.44 ms**. [Optical benchmark and timing method](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/results/cal/revalidation/optical.md)

[Follow the architecture in 21 diagrams](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/report/architecture/README.md) · [Explore the RTL and firmware](https://github.com/dragonlord1129/Unified-memory-architecture)

## Explore the hardware

| Project | What you’ll find |
| --- | --- |
| [RISC-V pipeline core](https://github.com/dragonlord1129/RISC-V-Pipeline-Core) | How a five-stage pipeline handles data hazards, forwarding and branches. |
| [SIMT GPU](https://github.com/dragonlord1129/GPU) | How four warps share 16 lanes, schedule instructions and coalesce memory accesses. |
| [EEG acquisition](https://github.com/dragonlord1129/EEG_FPGA) | Analog signal filtering and an I²C interface to the Pmod AD2 converter. |
| [Neural network hardware](https://github.com/dragonlord1129/NN_on_FPGA) | A Verilog neuron module for FPGA experiments. |
| [Digital logic](https://github.com/dragonlord1129/Digital_logic-Verilog) | Smaller Verilog designs, including an 8-bit ALU and round-robin logic. |

**Tools I use** · Vivado, Vitis HLS, Icarus Verilog, GTKWave, PYNQ, C/C++ and Python
