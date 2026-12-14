# Bibhav Jha

I build RISC-V processors and GPUs in Verilog and SystemVerilog. I study Electronics, Communication and Information Engineering at Pulchowk Campus in Nepal. My FPGA projects explore where a processor spends its cycles, from pipeline stalls to copies between memories.

[Portfolio](https://bibhavjha1129.com.np/) · [LinkedIn](https://www.linkedin.com/in/bibhav-jha-9a84b8210/)

## What does it cost to copy data to a GPU?

I connected a five-stage RISC-V CPU and a 16-lane GPU to the same 16 KiB of banked SRAM. To measure what sharing bought me, I ran the same kernels on a second design where the CPU copied inputs and results between private memories.

For a **16 × 16 matrix multiplication**, the GPU itself spent more cycles busy with shared memory (5,281 versus 4,248). Yet the complete job fell from **13,498 to 5,301 cycles** because the CPU could skip the copies. The simulation counts include launch and polling and end when the CPU can read the results.

[![Simulated job times with shared SRAM as a fraction of the split-memory design across matrix multiplication, FIR filtering, convolution and strided updates.](https://raw.githubusercontent.com/dragonlord1129/Unified-memory-architecture/main/research/figures/comparisons/runtime.png)](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/architecture-results.md)

[Explore the RTL and firmware](https://github.com/dragonlord1129/Unified-memory-architecture) · [Follow the data paths](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/report/architecture/README.md) · [Read the benchmarks and FPGA timing results](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/architecture-results.md)

## Explore the hardware

| Project | What you’ll find |
| --- | --- |
| [RISC-V pipeline core](https://github.com/dragonlord1129/RISC-V-Pipeline-Core) | How a five-stage pipeline handles data hazards, forwarding and branches. |
| [SIMT GPU](https://github.com/dragonlord1129/GPU) | How four warps share 16 lanes, schedule instructions and coalesce memory accesses. |
| [EEG acquisition](https://github.com/dragonlord1129/EEG_FPGA) | Analog signal filtering and an I²C interface to the Pmod AD2 converter. |
| [Neural network hardware](https://github.com/dragonlord1129/NN_on_FPGA) | A Verilog neuron module for FPGA experiments. |
| [Digital logic](https://github.com/dragonlord1129/Digital_logic-Verilog) | Smaller Verilog designs, including an 8-bit ALU and round-robin logic. |

**Tools I use** · Vivado, Vitis HLS, Icarus Verilog, GTKWave, PYNQ, C/C++ and Python
