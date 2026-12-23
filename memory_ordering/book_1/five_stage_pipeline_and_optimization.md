Each instruction moves through five sequential stages

1. **IF (Instruction Fetch):** Read the instruction from instruction memory/cache using the Program Counter (PC).
2. **ID (Instruction Decode / Register Read):** Decode the opcode and read source operands from the register file.
3. **EX (Execute / Address Calculation):** Perform ALU arithmetic/logic operations or compute branch targets and load/store effective addresses.
4. **MEM (Memory Access):** Read from or write to data memory/cache for load and store instructions.
5. **WB (Write Back):** Write the result back into the destination register.

In the diagram above, clock cycle 3 shows **Instruction 1** in `EX`, **Instruction 2** in `ID`, and **Instruction 3** in `IF` at the same instant. Without optimization, hazards stall the pipeline or flush wasted work, pushing CPI well above 1.0.

---

### Core Optimization Techniques

#### 1. Data Forwarding (Bypassing)

When an instruction in `EX` needs a register value produced by an older instruction currently in `EX`, `MEM`, or `WB`, waiting until `WB` wastes cycles.

- **Forwarding paths:** Dedicated multiplexers route results directly from `EX/MEM` or `MEM/WB` pipeline registers back into the `EX` ALU inputs.
- **Load-use hazard exception:** A load instruction only produces data at the end of `MEM`. If the next instruction needs that value in `EX`, the hardware inserts a **1-cycle stall (bubble)** and forwards from `MEM/WB` on the following cycle.

```txt
  ADD needs operands loaded before ready -> LW (load word) instruction in pipeline first -> LW only ready after MEM
  -> if ADD is right after LW -> ADD in EX, LW isn't ready -> ADD wait 1 cycle
```

#### 2. Control Hazard & Branch Optimization

Branches and jumps resolved late in the pipeline (`EX` or `MEM`) force speculative fetches to be discarded.

- example
  - branch(A) BEQ R1, R2, Target
  - fallthrough(B) the instruction right after BEQ
- predict is based on history and look up from BTB (Branch Target Buffer)
  - predict occurs when the instruction is in ID, not EX
    - if predict taken -> fetch instruction at target to IF
    - if predict fallthrough -> fetch instruction right after this to IF
  - when prediction is wrong, after the current finished EX, flush the wrong prediction and fetch the next in next cycle

#### 3. Structural Hazard Elimination

Structural hazards happen when two instructions in different stages compete for the same hardware resource in the same clock cycle.

- **Split caches (L1 I-cache & D-cache):** Separating caches for instruction fetch (`IF`) and data access (`MEM`) prevents memory port contention.
- **Multi-ported register files & dedicated ALUs:** register files: read ports for ID and write port for EX. ALUs also split for IF and EX
- **Separate branch/address adders:** Computing branch targets or memory addresses outside the main execution path keeps the primary ALU free.

#### 4. Compiler & Instruction-Level Scheduling

Hardware optimizations pair with compiler transformations to hide latency:

- **Instruction scheduling (hoisting):** Reordering independent instructions into load-delay or branch-delay slots so the pipeline stays full while waiting on dependencies.
- **Loop unrolling & software pipelining:** Reducing loop-branch overhead and increasing independent instructions between dependent operations.
  - software pipelining -> compiler translates -> next iteration's instruction and variables are fetched while the current is still moving -> the pipeline is full

#### 5. Pipeline Register & Clock Balancing

Throughput depends on the slowest stage (`f_clk` is set by the critical stage delay):

- **Balanced stage work:** Splitting heavy combinational logic (such as address generation or wide comparators) evenly across stages prevents a single stage from dictating a slow clock period.
- **Clock gating on stalls:** Freezing pipeline registers (`IF/ID`, `ID/EX`) and disabling switching on stalled stages reduces dynamic power without altering architectural state.

  - CPU -> pipeline -> pipeline register -> passing result from 1 stage to the next
  - if a stage is longer than clock cycle, it is split into 2 or more smaller stages
  - clock gating -> power optimization technique

---

### Trade-offs and Limits

- **Hardware complexity vs. clock speed:** Extra bypass muxes, hazard detection logic, and prediction tables add area, wire delay, and power overhead.
- **Fixed-stage ceiling:** A scalar five-stage pipeline caps steady-state throughput at **1 instruction per cycle** (`IPC ≤ 1.0`). Higher instruction throughput requires superscalar issue, out-of-order execution, or deeper pipelines—each trading simplicity and branch-misprediction cost for higher peak throughput.
