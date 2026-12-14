# Bibhav Jha

**Computer architecture · FPGA · RTL design**

I study Electronics, Communication and Information Engineering at Pulchowk Campus in Nepal. I build processors in Verilog and SystemVerilog and use simulation and FPGA timing reports to study how design choices affect performance.

## [A RISC-V CPU and SIMT GPU sharing one memory](https://github.com/dragonlord1129/Unified-memory-architecture)

How much time does an accelerator spend moving data? My [five-stage RISC-V core](https://github.com/dragonlord1129/RISC-V-Pipeline-Core) and [4-warp, 16-lane GPU](https://github.com/dragonlord1129/GPU) share 16 KiB of banked SRAM. I compared this design with a split-memory system that requires CPU copies and a scalar CPU running alone.

| Workload | CPU only | GPU + CPU copies | GPU + shared memory |
| --- | ---: | ---: | ---: |
| 16 × 16 matrix multiplication | 85,863 | 13,498 | **5,301** |
| Four-tap FIR, 512 outputs | 43,528 | 15,165 | **2,927** |
| 3 × 3 convolution, 512 outputs | 98,952 | 19,449 | **6,152** |

Counts are in cycles, including launch, polling and copies where applicable. For matrix multiplication, shared memory took **61% fewer cycles** than the split-memory design. For vector addition, the scalar CPU still won for one to three elements.

[Architecture walkthrough](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/report/architecture/README.md) · [Benchmarks and FPGA results](https://github.com/dragonlord1129/Unified-memory-architecture/blob/main/research/architecture-results.md) · [RTL and firmware](https://github.com/dragonlord1129/Unified-memory-architecture)

## More hardware projects

- [EEG acquisition](https://github.com/dragonlord1129/EEG_FPGA) — Analog filtering, signal acquisition and Pmod AD2 interfacing over I²C.
- [Neural network hardware](https://github.com/dragonlord1129/NN_on_FPGA) — A neuron module in Verilog for FPGA experiments.
- [Digital logic](https://github.com/dragonlord1129/Digital_logic-Verilog) — Building blocks including an 8-bit ALU and round-robin logic.

**Tools** · Vivado, Vitis HLS, Icarus Verilog, GTKWave, PYNQ, C/C++ and Python

[Portfolio](https://bibhavjha1129.com.np/) · [LinkedIn](https://www.linkedin.com/in/bibhav-jha-9a84b8210/)
