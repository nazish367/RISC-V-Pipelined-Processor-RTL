# RISC-V RV32I Pipelined Processor Subsystem (In Progress)

**Status:** Active Development (December 2026)  
**Target Flow:** Verilog RTL → Verification → VC SpyGlass Lint → Synopsys Design Compiler Synthesis

## Planned Microarchitecture
A 5-stage pipelined **RV32I RISC-V** processor subsystem designed to explore critical-path pipelining, data hazard forwarding, and clock-frequency vs. pipeline-register area trade-offs.

```mermaid
flowchart LR
    IF["IF Stage<br/>(PC & Instruction Mem)"] --> IF_ID["IF/ID<br/>Pipe Reg"]
    IF_ID --> ID["ID Stage<br/>(Decoder & RegFile)"]
    ID --> ID_EX["ID/EX<br/>Pipe Reg"]
    ID_EX --> EX["EX Stage<br/>(ALU & Branch Unit)"]
    EX --> EX_MEM["EX/MEM<br/>Pipe Reg"]
    EX_MEM --> MEM["MEM Stage<br/>(Data Memory)"]
    MEM --> MEM_WB["MEM/WB<br/>Pipe Reg"]
    MEM_WB --> WB["WB Stage<br/>(Writeback Mux)"]
    FW["Forwarding &<br/>Hazard Unit"] -.-> ID
    FW -.-> EX
```

## Key Design & PPA Goals
* **5-Stage Pipeline Partitioning:** Isolate instruction fetch, decode, ALU execution, memory access, and writeback stages to maximize clock frequency ($F_{\max}$).
* **Hazard Resolution:** Implement EX/MEM and MEM/WB data forwarding paths alongside a load-use stall controller to minimize CPI penalties.
* **Synthesis & Timing Trade-Off Study:** Compare unpipelined vs. 5-stage pipelined critical paths, flip-flop area overhead, and setup slack in Synopsys Design Compiler.
