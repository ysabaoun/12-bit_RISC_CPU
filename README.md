# **12-Bit RISC CPU Design Specification**

A compact, word-addressed pipelined processor tailored for resource-constrained FPGA targets.

# **1\. System Metadata & Parameters**

* Target Hardware: Lattice iCE40UP5K FPGA (UPduino 3.1 board)  
* Architecture: LC-3-inspired, word-addressed, 3-stage pipeline, signed arithmetic  
* Word Size: 12 bits  
* Address Space: 4096 words (0x000 to 0xFFF)  
* Clocking: Single system clock with dual-port synchronous memory primitives

# **2\. Overview & Architectural Parameters**

## **Core Architecture Components**

* General-Purpose Registers: 8 registers (R0 through R7), 12 bits wide. Registers are partitioned into two architectural banks to optimize immediate instruction encoding.  
* Dedicated Registers:  
  * Program Counter (PC): 12-bit register addressing program memory.  
  * Instruction Register (IR): 12-bit register holding the current opcode and operands.  
  * Condition Flags: 3-bit register (NZP: Negative, Zero, Positive), updated on arithmetic, logical, and memory load operations.  
* Primary Memory: Dual-port synchronous Embedded Block RAM (EBR), 4096 words x 12 bits. The design utilizes 12 physical 4K-bit EBR blocks on the iCE40UP5K configured in parallel.  
  * Port A: Dedicated to Instruction Fetch (IF), reading program instructions sequentially or via branch target redirection.  
  * Port B: Dedicated to Data Read and Write (ID/EX stage) and Memory-Mapped I/O address decoding.  
* Pipeline Structure: 3 discrete stages: Instruction Fetch (IF), Instruction Decode/Execute/Memory (ID/EX), and Writeback (WB).  
* Branch Handling: Naive static prediction (Always Taken) coupled with a 1-cycle squash mechanism on mispredicted (not-taken) branches. Misprediction penalty is fixed at 1 clock cycle.  
* Hardware Execution Control (SYS\_CTRL): Dedicated physical EN (enable/halt) and RST (reset) I/O signals mapped into a single control word (`0xFF4`). Handled directly in hardware at the highest priority, bypassing OS polling. When EN is de-asserted (0), the CPU freezes via synchronous clock enable gating (no PC, pipeline, register, flag, or memory advancement). When RST is asserted (1), the CPU resets immediately to its initial state regardless of EN.

# **3\. Instruction Set Architecture (ISA)**

## **Instruction Set Summary Table**

| Opcode | Mnemonic | Bits \[11:9\] | Format \[8:0\] | Operation Description |
| :---- | :---- | :---- | :---- | :---- |
| 000 | BR(n/z/p) | 000 | \[n:1\]\[z:1\]\[p:1\]\[offset6:6\] | If ((n & N) \| (z & Z) \| (p & P)), PC \= (PC \+ 1\) \+ sext(offset6) |
| 001 | ADD | 001 | \[0:1\]\[DR:2\]\[SR1:3\]\[SR2:3\] | R\[0-3\] \= R\[SR1\] \+ R\[SR2\], set NZP |
| 001 | ADDI | 001 | \[1:1\]\[DR:2\]\[SR1:3\]\[imm3:3\] | R\[4-7\] \= R\[SR1\] \+ sext(imm3), set NZP |
| 010 | AND | 010 | \[0:1\]\[DR:2\]\[SR1:3\]\[SR2:3\] | R\[0..3\] \= R\[SR1\] & R\[SR2\], set NZP |
| 010 | ANDI | 010 | \[1:1\]\[DR:2\]\[SR1:3\]\[imm3:3\] | R\[4..7\] \= R\[SR1\] & sext(imm3), set NZP |
| 011 | NOT | 011 | \[DR:3\]\[SR1:3\]\[000:3\] | R\[DR\] \= \~R\[SR1\], set NZP |
| 100 | LDR | 100 | \[DR:3\]\[BaseR:3\]\[offset3:3\] | R\[DR\] \= MEM\[R\[BaseR\] \+ sext(offset3)\], set NZP |
| 101 | STR | 101 | \[SR:3\]\[BaseR:3\]\[offset3:3\] | MEM\[R\[BaseR\] \+ sext(offset3)\] \= R\[SR\] |
| 110 | JMP / RET | 110 | \[0:1\]\[00:2\]\[BaseR:3\]\[000:3\] | PC \= R\[BaseR\] (RET is implemented as JMP R7) |
| 110 | JSR | 110 | \[1:1\]\[offset8:8\] | R7 \= PC \+ 1, PC \= (PC \+ 1\) \+ sext(offset8) |
| 111 | SHF | 111 | \[DR:3\]\[SR:3\]\[dir:1\]\[amt:2\] | Logical shift (zero-padded); dir: 0 \= left, 1 \= right; amt \= 00..11 shifts by 0..3 bits (or map 00 to 4 if preferred). |

## **Monospaced Bit-Field Encoding Diagram**

```
Bit:    11 10  9 |  8 |  7  6 |  5  4  3 |  2  1  0
       ----------+----+-------+----------+---------
BR:     0  0  0  |  n | z | p |     PCoffset6      |
ADD:    0  0  1  |  0 |  DR   |   SR1    |   SR2   |  (DR selects R0-R3)
ADDI:   0  0  1  |  1 |  DR   |   SR1    |  imm3   |  (DR selects R4-R7)
AND:    0  1  0  |  0 |  DR   |   SR1    |   SR2   |  (DR selects R0-R3)
ANDI:   0  1  0  |  1 |  DR   |   SR1    |  imm3   |  (DR selects R4-R7)
NOT:    0  1  1  |     DR     |   SR1    |  0  0  0 |
LDR:    1  0  0  |     DR     |  BaseR   | offset3 |
STR:    1  0  1  |     SR     |  BaseR   | offset3 |
JMP:    1  1  0  |  0 |  0  0 |  BaseR   |  0  0  0 |
JSR:    1  1  0  |  1 |         PCoffset8          |

SHF:    1  1  1  |     DR     |    SR    | dir| amt|  (dir: 0=LSL, 1=LSR, zero-pad)

```

# **4\. Register Bank Convention**

The 8 general-purpose registers (R0 to R7) are logically split into two 4-register groups to maximize immediate field density in 12-bit encodings.

* Lower Bank (R0 \- R3): Designated for mathematical, logical, and temporary computation results. Register-to-register arithmetic (ADD, AND) defaults to targets in this range via 2-bit destination fields (decoded as `{1'b0, DR[1:0]}`).  
* Upper Bank (R4 \- R7): Designated for counters, loop indices, memory pointers, and immediate results. Immediate operations (ADDI, ANDI) target this bank exclusively (decoded as `{1'b1, DR[1:0]}`).  
* Link Register (R7): Holds the return link address (`PC + 1`) during subroutine calls via `JSR`. Subroutine returns execute as `JMP R7`.  
* Inter-Bank Moves: A register move from the lower bank to the upper bank uses an immediate addition with zero: `ADDI R4, R0, #0`.  
* Global Operating Pointer (R6): Reserved as the OS and system constant pointer. R6 is initialized to `0x000` on hardware reset to provide base-register access to OS routines and literal pools via small base-plus-offset addressing (`LDR`/`STR`).

# **5\. Pipeline Architecture & Branch Prediction**

The CPU implements a 3-stage synchronous pipeline: Instruction Fetch (IF), Instruction Decode/Execute (ID/EX), and Register Writeback (WB).

## **Pipeline Stages and Registers**

| Pipeline Entity | Clock Edge Action | Carried State / Signals |
| :---- | :---- | :---- |
| Stage 1: IF | Fetches instruction at current PC via EBR Port A. Advances PC sequentially (`PC + 1`). | Next PC, fetched instruction raw data. |
| Register: IF\_ID | Latches fetched data into execution state. | `pc_plus_1_id`, `ir_id`, `valid_id` |
| Stage 2: ID/EX | Decodes instruction, selects operands, evaluates ALU/shift logic, initiates EBR Port B read/write, computes branch targets and evaluations. | ALU result, memory read address, memory write data, destination register pointer, control signals. |
| Register: ID\_WB | Latches execution output for final destination assignment. | `dr_wb`, `alu_or_mem_result`, `reg_write_en_wb`, `flag_write_en_wb` |
| Stage 3: WB | Commits result to register file (R0-R7) and commits condition flags (NZP). | Target register write port. |

## **Branch Prediction & Squash Mechanism**

* Static Prediction Strategy: Always Taken (via small register-based BTB). Because iCE40 EBR reads are synchronous, the opcode is not available during IF. A small direct-mapped Branch Target Buffer (e.g., 8 or 16 entries indexed by PC\[3:0\] storing valid, tag, and target) is queried in IF so previously seen BR instructions redirect immediately to the predicted target with zero cycle penalty on loop-back. On the very first encounter (BTB miss), the branch redirects once decoded in IF/ID and populates the BTB.  
* Misprediction Detection: In the ID/EX stage, the NZP condition flags are evaluated against the instruction's n/z/p bits. If the branch evaluates to Not-Taken (contradicting the Always Taken guess), it is a misprediction, and the PC is redirected back to the fall-through address (saved pc\_plus\_1\_id).  
* Pipeline Flush: On a not-taken misprediction (or when the target differs on JMP/JSR), the `valid_id` bit in the IF\_ID pipeline register is cleared to `0`, and `ir_id` is replaced with `12'h000` (NOP).  
* Squash Gating: A cleared `valid_id` signal directly gates off `reg_write_en`, `mem_write_en`, and `flag_write_en` for the flushed cycle, ensuring zero architectural side effects.  
* Note on Loop Benefit: For a loop executing N iterations, Always Taken correctly predicts the first N-1 backward branches and only pays the 1-cycle squash penalty once upon loop exit.

## **Data Forwarding**

To prevent data stalls on read-after-write (RAW) register dependencies, a 2-to-1 forwarding multiplexer is implemented between the WB stage and the ID/EX operand muxes:

* Forwarding Check: If `dr_wb` equals `sr1_id` (or `sr2_id`) and `reg_write_en_wb` is active, the forward path routes `alu_or_mem_result` directly into the ALU input operand bus.  
* Forwarding bypasses the physical register file read latency, preserving single-cycle instruction execution across arithmetic chains.

# **6\. Memory Map & MMIO**

Memory is word-addressed (12-bit address, 12-bit data) covering 4096 addressable locations.

| Address Range | Allocation | Access Type | Description |
| :---- | :---- | :---- | :---- |
| `0x000 - 0x0FF` | OS / Reset Vector | R/W (or ROM) | Reset jump, interrupt vectors, OS I/O service routines, constant literal pool |
| `0x100 - 0xFEF` | User Space | R/W | User executable code, global variables, heap, and call stack (stack grows downward from `0xFEF`) |
| `0xFF0` | LED\_REG | R/W | UPduino RGB status and external user LED output register |
| `0xFF1` | BTN\_DATA | R | Debounced pushbutton and slider switch inputs |
| `0xFF2` | BTN\_STATUS | R | Status flags: bit \[11\] \= 1 indicates unread button press (hardware auto-clears on read of `0xFF1`) |
| `0xFF3` | SYS\_TICK | R | Free-running hardware system timer for delays and benchmarks; gated by cpu\_en so it halts alongside the CPU when EN \= 0\. |
| `0xFF4` | SYS\_CTRL | R | Hardware execution control word: bit \[0\] \= EN (1 \= run, 0 \= halt/freeze CPU), bit \[1\] \= RST (1 \= reset CPU, highest priority). Driven directly by physical I/O pins in hardware; not polled by the OS. |
| `0xFF5 - 0xFFF` | Reserved | N/A | Reserved address space for future expansion peripherals |

## **Hardware Halt (EN) and Reset (RST) Control**

* Priority Hierarchy: Physical RST (bit \[1\]) has the highest priority, followed by physical EN (bit \[0\]). If RST is asserted (1), the CPU resets immediately even if EN is 0 (halted).  
* Bit Layout (0xFF4 \- SYS\_CTRL):  
  * Bit \[0\] (EN): 1 \= CPU enabled (normal execution), 0 \= CPU halted (clock-enabled freeze).  
  * Bit \[1\] (RST): 1 \= Reset active (PC \= 0x000, R6 \= 0x000, clear pipeline valid bits, IR \= 12'h000, NZP \= 3'b010), 0 \= Normal operation.  
  * Bits \[11:2\]: Reserved (read as 0).  
* Verilog Priority Order: In all clocked always blocks (PC, pipeline registers, regfile, NZP flags, SYS\_TICK), evaluate if (rst\_sync) before else if (en\_sync) so RST resets PC \= 0x000, R6 \= 0x000, NZP \= 3'b010, and pipeline valid bits immediately even while EN \= 0\.  
* FPGA Implementation Note (iCE40UP5K): Instead of gating the physical clock line (which causes skew and timing issues on FPGAs), wire EN as a synchronous clock-enable (cpu\_en) on the PC, pipeline registers (IF\_ID, ID\_WB), register file write enable, NZP flag update, SYS\_TICK, and EBR Port B write enable. Debounce/synchronize both physical input pins through a 2-flip-flop synchronizer before feeding them into the CPU control logic.  
* Hardware Override: Because SYS\_CTRL is driven by physical I/O pins and acts directly on the CPU control logic, user code and the OS cannot override or suppress a physical halt or reset.

## **Synchronous EBR Timing Alignment**

Because Lattice iCE40 EBR read ports have a 1-clock-cycle synchronous read latency, memory loads require careful timing alignment:

* Port B Address Setup: The memory address (ALU base \+ offset calculation) is presented to Port B in ID/EX.  
* MMIO Flag Registering: An address decode flag (`is_mmio = (addr >= 12'hFF0)`) is evaluated and registered on the Port B clock edge as `is_mmio_q`.  
* Read Multiplexing: In the WB cycle, if `is_mmio_q` is high, the data source mux selects the registered peripheral bus output; otherwise, it selects the synchronous EBR data output.

# **7\. OS Subroutine Conventions (LC-3 Style)**

OS services are implemented as lightweight LC-3-style supervisor subroutines within low memory (`0x000 - 0x0FF`).

## **Calling Conventions**

* Input/Output Data: Register `R0` is the standard accumulator used to pass inputs to and receive return data from OS routines.  
* Linkage: Register `R7` holds the return address generated by `JSR`.  
* Constant Addressing: Register `R6` points to `0x000`, enabling compact `LDR`/`STR` instructions to access system pointers without loading large absolute literals.

## **Assembly Pattern: OS\_WRITE\_LED**

```
; OS_WRITE_LED: Writes lower bits of R0 to LED_REG (0xFF0)
; Inputs: R0 = LED patterns
; Clobbers: R4
OS_WRITE_LED:
    ADDI R4, R6, #-16       ; R4 = 0x000 - 16 = 0xFF0 (Base pointer to MMIO)
    STR  R0, R4, #0         ; Store R0 into MEM[0xFF0]
    JMP  R7                 ; Return to caller (RET)
```

## **Assembly Pattern: OS\_POLL\_BTN**

```
; OS_POLL_BTN: Blocks until button pressed, returns button state in R0
; Outputs: R0 = Debounced button state
; Clobbers: R4
OS_POLL_BTN:
    ADDI R4, R6, #-14       ; R4 = 0x000 - 14 = 0xFF2 (BTN_STATUS)
POLL_LOOP:
    LDR  R0, R4, #0         ; Load BTN_STATUS into R0
    BRzp POLL_LOOP          ; If bit [11] is 0 (positive/zero), continue polling
    ADDI R4, R6, #-15       ; R4 = 0x000 - 15 = 0xFF1 (BTN_DATA)
    LDR  R0, R4, #0         ; Read debounced data (clears status flag in hardware)
    JMP  R7                 ; Return to caller (RET)
```

