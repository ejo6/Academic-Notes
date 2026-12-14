**Practice based off of**: https://maestrood.github.io/teaching/3350/practice/?t=cpu&p=compare
## Table of Contents

- [[CS3350A/Chapter 4/Final Review#Pipelining| Pipelining]]
	- [[CS3350A/Chapter 4/Final Review#Pipelined time and speedup| Pipelined time and speedup]]
- [[CS3350A/Chapter 4/Final Review#Pipeline Hazards| Pipeline Hazards]]
	- [[CS3350A/Chapter 4/Final Review#Data dependencies| Data dependencies]]
	- [[CS3350A/Chapter 4/Final Review#Stalls and forwarding| Stalls and forwarding]]
	- [[CS3350A/Chapter 4/Final Review#Cycles for a loop| Cycles for a loop]]
	- [[CS3350A/Chapter 4/Final Review#Reordering to remove stalls| Reordering to remove stalls]]
	- [[CS3350A/Chapter 4/Final Review#Branch delay slots| Branch delay slots]]
	- [[CS3350A/Chapter 4/Final Review#Choosing optimizations| Choosing optimizations]]
- [[CS3350A/Chapter 4/Final Review#Beyond Pipelining| Beyond Pipelining]]
	- [[CS3350A/Chapter 4/Final Review#Register renaming| Register renaming]]
	- [[CS3350A/Chapter 4/Final Review#Loop unrolling| Loop unrolling]]
	- [[CS3350A/Chapter 4/Final Review#VLIW scheduling| VLIW scheduling]]

## Pipelining 
---
### Pipelined time and speedup
#### Question 1
Accessing memory takes 400 ps (IF, MEM), the ALU takes 100 ps (EX), and accessing registers takes 150 ps (ID, WB). A program runs 4 lw instructions with no hazards.

How long does it take on a single-cycle datapath, and on a pipelined one? What is the actual speedup?

**A:**
- **Single-cycle:** 
	- $4\cdot (400 + 400 + 100 +  150 + 150) = 4800$
- **Pipelined:** $3200$
	- Fill time  $= (5 - 1) \cdot 400 = 1600$
	- Execution time $= (4 \cdot 400)=1600$
	- 400 would be the clock since it's the slowest stage
- **Actual speedup:** $4800 - 3200 = 1600$

#### Question 2
Accessing memory takes 400 ps (IF, MEM), the ALU takes 200 ps (EX), and accessing registers takes 100 ps (ID, WB). A program runs 8 lw instructions with no hazards.

How long does it take on a single-cycle datapath, and on a pipelined one? What is the actual speed

**A:**
- **Single-cycle:** 
	- $8\cdot (400 + 400 + 200 + 100 + 100) = 9600$
- **Pipelined:** $4800$
	- Fill time  $= (5 - 1) \cdot 400 = 1600$
	- Execution time $= (8 \cdot 400)=3200$
	- 400 would be the clock since it's the slowest stage
- **Actual speedup:** $9600 / 4800 = 2$

---

## Pipeline Hazards
---
### Data dependencies
#### Question 1
Which instructions read a register written by an earlier instruction (a RAW dependency)? List their numbers.
```
1: addi $t2, $t1, 2
2: or $t0, $t0, $t1
3: sub $t0, $s0, $s0
4: or $s0, $t0, $s0
5: addi $t0, $t1, 40
```

**A:**
- **Instructions:** 4
	1. $t2 w
	2. $t0 w
	3. $t0 w
	4. $s0 w, **r $t0**
	5. $t0 w

#### Question 2
What data dependencies are present in this code? For each type, list every dependency as the register and the two instruction numbers, like `$t1 1-3` (write none if there are none). Only count a dependency when no instruction in between writes the same register; ignore read-after-read.

```
1: xor $t4, $s3, $s3
2: or $t4, $t1, $s0
3: lw $t2, 8($s0)
4: lw $t0, 0($s3)
5: xor $t4, $s3, $t1
6: add $t1, $t0, $s3
```

**A:**
- **RAW:** $t1 2-6, $t1 5-6
- **WAR** $t1 2-6, $t1 5-6
- **WAW:** $t4 1-2, $t4 2-5

---

### Stalls and forwarding
#### Question 1
Classic 5-stage pipeline (IF ID EX MEM WB). The register file is written in the first half of a cycle and read in the second half, and instruction and data memory are separate, so there are no structural hazards.

```
1: sw $t1, 32($s0)
2: lw $t2, 24($t2)
3: addi $t1, $t0, 29
4: and $t0, $t2, $t0
```

How many cycles does the code take on the basic datapath (no forwarding), including stalls? How many stalls (nops) are needed with ALU-ALU and MEM-ALU forwarding, and how many if MEM-MEM forwarding is added too?

**A:**
- **Cycles, basic datapath:** 9
	- Only real hazard is RAW, 2-4 on `$t2` 
	- `lw` IF in cycle 2, ID in 3, EX in 4, MEM in 5, WB in 6
	- `and` needs to wait until after `lw` MEM step (5) to EX, causing 1 stall
	- $5+(4-1)+1=9$
- **Stalls with ALU-ALU + MEM-ALU:** 0
- **Stalls with MEM-MEM too:** 0

#### Question 2
Classic 5-stage pipeline (IF ID EX MEM WB). The register file is written in the first half of a cycle and read in the second half, and instruction and data memory are separate, so there are no structural hazards.

```
1: sw $t2, 0($t2)
2: addi $t0, $t2, 29
3: lw $t2, 24($s0)
4: sw $t2, 20($t2)
5: and $s0, $t0, $t0
```

How many cycles does the code take on the basic datapath (no forwarding), including stalls? How many stalls (nops) are needed with ALU-ALU and MEM-ALU forwarding, and how many if MEM-MEM forwarding is added too?

**A:**
- **Cycles, basic datapath:** 11
	- RAW on `$t0` 2-5, no issue
	- RAW on `$t2` 3-4, needs 2 stalls
	- $5 + (4 - 1) + 2 = 11$
- **Stalls with ALU-ALU + MEM-ALU:** 1
- **Stalls with MEM-MEM too:** 1

#### Question 3
What kind of hazard, if any, does each situation create in a 5-stage pipeline?

1. j Loop is fetched, and the instruction after it in memory has already entered the pipeline.
2. `beq` `$t0`, `$t1`, Done is fetched, but its outcome is not known until EX, so the next instruction to fetch is unknown.
3. `lw` `$t0`, 0(`$s0`) is followed immediately by add `$t1`, `$t0`, `$t2`.

**A:**
- **1:** Control hazard
- **2:** Control hazard
- **3:** Data hazard

---
### Cycles for a loop
#### Question 1
Consider the following fragment of MIPS code.

```
loop: lw   $t2, 0($s0)
      sw   $t2, 4($s0)
      addi $s1, $s1, 1
      bne  $s1, $s2, loop
      add  $v0, $t0, $zero
```

Assuming the **basic datapath**, how many cycles does it take to execute two loop iterations within the code fragment (therefore, excluding the `add`)?

**A:**
- **Cycles:** 15
	- RAW hazard `$t2` 1-2 (2 cycle stall), twice
	- RAW hazard `$s1` 3-4 (2 cycle stall), twice
	- Control hazard 4-5 (2 cycle stall), twice
	- 2 iterations of 4 instructions
	- Fill time of 4
	- $4+4+(5-1)+12=24$

#### Question 2
Consider the following fragment of MIPS code.

```
loop: sll  $t2, $t0, 1
      addi $t5, $t5, 1
      add  $t1, $t1, $t2
      bne  $t5, $s2, loop
      sub  $t1, $t5, $zero
```

Assuming the **basic datapath**, how many cycles does it take to execute three loop iterations within the code fragment (therefore, excluding the `sub`)?

**A:**
- **Cycles:**
	- RAW hazard `$t2` 1-3 (1 cycle stall), 3 times 
	- RAW hazard `$t5` 2-4 mitigated by a stall for `$t2` 
	- Control hazard 4-5, (2 cycle stall), 3 times
	- 3 iterations of 4 instructions
	- 4 cycle fill time
	- $4\cdot3+(5-1)+3+6=25$

---

### Reordering to remove stalls
#### Question 1
These instructions run on the classic 5-stage pipeline with ALU-ALU and MEM-ALU forwarding, but no MEM-MEM forwarding, so an instruction that uses a loaded value right after the `lw` stalls for one cycle.

How many stalls (`nop`s) does the code below need as written? Count every stall cycle, so an instruction that has to wait two cycles needs 2. Drag the instructions into an order that computes the same results with as few stalls as possible (different offsets from `$s0` are different words), then give the stalls in your order.

>[!note] Ordering on site

**A:**
- **Stalls `nop`s as written:** 
	- 2. RAW on `$t0`, stall one cycle
	- 6. RAW on `$t7`, stall one cycle

#### Question 2
These instructions run on the classic 5-stage pipeline with ALU-ALU and MEM-ALU forwarding, but no MEM-MEM forwarding, so an instruction that uses a loaded value right after the `lw` stalls for one cycle.

How many stalls (`nop`s) does the code below need as written? Count every stall cycle, so an instruction that has to wait two cycles needs 2. Drag the instructions into an order that computes the same results with as few stalls as possible (different offsets from `$s0` are different words), then give the stalls in your order.

>[!note] Ordering on site

**A:**
- **Stalls `nop`s as written:** 
	- RAW `$t4` 1-2 (1 cycle)
	- RAW `$t5` 4-5 (1 cycle)

---

### Branch delay slots
#### Question 1

This code runs with delayed branching: the instruction right after a branch or jump (its delay slot) always runs, whether or not the branch is taken. `$s1` holds 3.

```
	  addi $t0, $zero, 0
      addi $t1, $zero, 0
Loop: beq  $t0, $s1, Exit
      addi $t1, $t1, 2    # branch delay slot
      addi $t0, $t0, 1
      j    Loop
      nop                 # jump delay slot
Exit:
```

How many times does the instruction in the branch delay slot run, and what is in `$t1` when the code reaches `Exit`?

**A:**
- **Times the slot runs:** 
	- `$t0` = 0, `$t1` = 0
	- `0 != 3`
		- `$t1=2`, `$t0=1`
	- `1 != 3`
		- `$t1=4`, `$t0=2`
	- `2 != 3`
		- `$t1=6`, `$t0=3`
	- `3 == 3`
		- branch delay slot still runs, `$t1=8`
		- go to `Exit`
- **`$t1` at `Exit`:** 8

#### Question 2
This code runs with delayed branching: the instruction right after a branch or jump (its delay slot) always runs, whether or not the branch is taken. `$s1` holds 5.

```
	  addi $t0, $zero, 0
      addi $t1, $zero, 0
Loop: addi $t0, $t0, 1
      bne  $t0, $s1, Loop
      addi $t1, $t1, 2    # branch delay slot
Exit:
```

How many times does the instruction in the branch delay slot run, and what is in `$t1` when the code reaches `Exit`?

**A:**
- **Times the slot runs:** 
	- `$t0` = 0, `$t1` = 0, `$s1`=5
	- `$t0=1`, `1 != 5`, `$t1=2`
		$\vdots$ 
	- `$t0=5`, `5 == 5`, `$t1=10`
- **`$t1` at `Exit`:** 10

---
### Choosing optimizations
#### Question 1
Consider the following fragment of MIPS code.

```
loop: beq  $s1, $s2, end
      add  $t0, $t0, $t1
      addi $s1, $s1, 1
      j    loop
end:  sw   $t0, 0($s1)
```

Starting from the **basic datapath**, which of these would reduce the number of clock cycles needed to execute the loop two times (excluding the `sw` after it)? Consider each one added on its own. Delayed branching goes with a branch comparator in ID, so count it only if filling the branch delay slot saves cycles beyond what the comparator saves.

Reduces the clock cycles

**A:**
- All hazards are control
- [ ] **ALU-ALU forwarding**
- [ ] **MEM-ALU forwarding**
- [ ] **MEM-MEM forwarding**
- [ ] **Re-ordering the code (e.g. filling the load delay slot)**
- [x] **Branch comparator in the ID stage**
- [ ] **Delayed branching (filling the branch delay slot)**
- [x] **Branch prediction (assume it is always right)**
- [ ] **A higher clock rate**

#### Question 2
Consider the following fragment of MIPS code.

```
loop: sll  $t2, $t0, 1
      addi $t6, $t6, 1
      add  $t1, $t1, $t2
      bne  $t6, $s2, loop
      add  $v0, $t0, $zero
```

Starting from the **basic datapath**, which of these would reduce the number of clock cycles needed to execute the loop two times (excluding the `sw` after it)? Consider each one added on its own. Delayed branching goes with a branch comparator in ID, so count it only if filling the branch delay slot saves cycles beyond what the comparator saves.

Reduces the clock cycles

**A:**
```
loop: sll  $t2, $t0, 1
      addi $t6, $t6, 1
      add  $t1, $t1, $t2
      # RAW 2-6
      bne  $t6, $s2, loop
      # Control hazard
      # Control hazard
      add  $v0, $t0, $zero
```
- [ ] **ALU-ALU forwarding**
- [x] **MEM-ALU forwarding**
- [ ] **MEM-MEM forwarding**
- [ ] **Re-ordering the code (e.g. filling the load delay slot)**
- [x] **Branch comparator in the ID stage**
- [ ] **Delayed branching (filling the branch delay slot)**
- [x] **Branch prediction (assume it is always right)**
- [ ] **A higher clock rate**

#### Question 3
Consider the following fragment of MIPS code.

```
loop: beq  $s1, $s2, end
      add  $t0, $t0, $t1
      addi $s1, $s1, 1
      j    loop
end:  sw   $t0, 0($s1)
```

Starting from the **basic datapath**, which of these would reduce the number of clock cycles needed to execute the loop two times (excluding the `sw` after it)? Consider each one added on its own. Delayed branching goes with a branch comparator in ID, so count it only if filling the branch delay slot saves cycles beyond what the comparator saves.

Reduces the clock cycles

**A:**
```
sub $t0, $s1, $t2
sw $t2, 4($t3)
# RAW
add $t3, $t0, $t2
# RAW
# RAW
beq $t3, $zero, Exit
# Control hazard
# Control hazard
```
- [x] **ALU-ALU forwarding**
- [x] **MEM-ALU forwarding**
- [ ] **MEM-MEM forwarding**
- [ ] **Re-ordering the code (e.g. filling the load delay slot)**
- [x] **Branch comparator in the ID stage**
- [ ] **Delayed branching (filling the branch delay slot)**
- [x] **Branch prediction (assume it is always right)**
- [ ] **A higher clock rate**

## Beyond Pipelining
---
### Register renaming
#### Question 1
Rename the registers so every result gets a new value name. Initially `$t4` = `V0`, `$t5` = `V1`, `$t1` = `V2`, `$t6` = `V3`. Name new results `V4`, `V5`, … in order (for example `add V4, V0, V1`).

**A:**

| Instruction         | Renamed (A)       |
| ------------------- | ----------------- |
| `addi $t4, $t1, 21` | `addi V4, V2, 21` |
| `sub $t4, $t4, $t5` | `sub V5, V4, V1`  |
| `or $t1, $t4, $t4`  | `or V6, V5, V5`   |
| `sub $t1, $t4, $t1` | `sub V7, V5, V6`  |

#### Question 2
Registers are renamed as each instruction issues: initially `$t3` = `V0`, `$t6` = `V1`, `$t4` = `V2`, `$t0` = `V3`, and each new result gets the next name (`V4`, `V5`, …).

Which value name does each register hold at the end? How many WAR and WAW dependencies does renaming remove? The Renamed column is there for your rough work.

**A:**

| Instruction            | Renamed              |
| ---------------------- | -------------------- |
| `1: addi $t0, $t4, 12` | `1: addi V4, V2, 12` |
| `2: addi $t0, $t3, 9`  | `2: addi V5, V0, 9`  |
| `3: add $t0, $t0, $t3` | `3: add V6, V5, V0`  |
| `4: and $t6, $t6, $t4` | `4: and V7, V1, V2`  |

- **`$t3` holds:** `V0` 
- **`$t6` holds:** `V7`
- **`$t4` holds:** `V2`
- **`$t0` holds:** `V6`
- **False (WAR + WAW) dependencies removed:** 2

#### Question 3
Use register renaming: give each result a new value name (`V4`, `V5`, … in order). In each row, write the new name under the register that instruction writes (leave the other register columns blank), and write the renamed instruction.

**A:**

| Instruction         | `$t6` | `$t0` | `$t3` | `$t2` | ——— | Renamed instruction |
| ------------------- | ----- | ----- | ----- | ----- | --- | ------------------- |
| Initially           | `V0`  | `V1`  | `V2`  | `V3`  |     | —                   |
| `sub $t3, $t0, $t0` | V0    | V1    | V4    | V3    |     | `sub V4, V1, V1`    |
| `xor $t2, $t6, $t3` | V0    | V1    | V4    | V5    |     | `xor V5, V0, V4`    |
| `xor $t0, $t6, $t2` | V0    | V6    | V4    | V5    |     | `xor V6, V0, V5`    |
| `and $t3, $t0, $t3` | V0    | V6    | V7    | V5    |     | `and V7, V6, V4`    |
| `add $t0, $t3, $t2` | V0    | V8    | V7    | V5    |     | `add V8, V7, V5`    |

---
### Loop unrolling
#### Question 1
This loop processes an array of 64 ints:

```MIPS
Loop: lw   $t0, 0($s1)
      addu $t0, $t0, $s2
      sw   $t0, 0($s1)
      addi $s1, $s1, -4
      bne  $s1, $zero, Loop
```

It is unrolled 4 times: the body is copied 4 times with adjusted offsets, and the pointer update and branch run once per new iteration. How many instructions run before and after unrolling, and how many branches run after?

**A:**
- **Instructions before:** $5 \cdot 64 = 320$
- **Instructions after:** $(4 \cdot 3  +2) \cdot 16 = 224$ 
	- (4 unrolls of 3 instructions + pointer and branch once) 16 iterations
- **Branches after:** 16

#### Question 2
This loop walks backwards through an array of 200 ints:
```MIPS
Loop: lw   $t0, 0($s1)
      addu $t0, $t0, $s2
      sw   $t0, 0($s1)
      addi $s1, $s1, -4
      bne  $s1, $zero, Loop

```

It is unrolled 2 times, so each new iteration handles 2 elements and updates `$s1` once. How many times does the new loop run? What immediate does its `addi` use? What offset does the 2nd copy's `lw` use?

- **Iterations:** $200 / 2 = 100$ 
- **`addi` immediate:** -8
- **Offset in copy 2:** -4

#### Question 3
This loop processes an array of 128 ints:

```MIPS
Loop: lw   $t0, 0($s1)
      addu $t0, $t0, $s2
      sw   $t0, 0($s1)
      addi $s1, $s1, -4
      bne  $s1, $zero, Loop
```

It is unrolled 4 times: the body is copied 4 times with adjusted offsets, and the pointer update and branch run once per new iteration. How many instructions run before and after unrolling, and how many branches run after?

**A:**
- **Instructions before:** $128 \cdot 5 = 640$
- **Instructions after:** $(4 \cdot 3 + 2) \cdot 32= 448$ 
- **Branches after:** 32

---

### VLIW scheduling
#### Question 1
A 2-issue extension of MIPS: the first slot of each issue packet must be an arithmetic instruction or a branch, the second a `lw` or `sw`. Instructions in the same packet must be independent. The datapath has all forwarding, but a load needs one instruction (cycle) between it and the use of the loaded value; insert `nop` where no instruction fits.

```
1: lw $t0, 12($s0)
2: lw $t1, 12($s0)
3: or $t2, $t1, $s1
4: or $t3, $s2, $s1
5: sw $t2, 4($s0)
6: or $t5, $s2, $s2
```

First, without reordering: the instructions issue in program order, and an instruction may share a packet with the one before it. What is the CPI? Then rearrange the code for the best performance. What is the CPI now?

**A:**
- **CPI without reordering:** $6/6=1$
- **CPI with reordering:** $4/6=0.67$

#### Question 2
A 2-issue extension of MIPS: the first slot of each issue packet must be an arithmetic instruction or a branch, the second a `lw` or `sw`. Instructions in the same packet must be independent. The datapath has all forwarding, but a load needs one instruction (cycle) between it and the use of the loaded value; insert `nop` where no instruction fits.

```MIPS
1: lw $t0, 12($s0)
2: lw $t1, 4($s0)
3: lw $t2, 4($s0)
4: sw $t0, 8($s0)
5: lw $t4, 12($s0)
```

First, without reordering: the instructions issue in program order, and an instruction may share a packet with the one before it. What is the CPI? Then rearrange the code for the best performance. What is the CPI now?

**A:**
- **CPI without reordering:**  $5/5 =1$ 
	- no RAWs, 5 cycles
- **CPI with reordering**: $5/5 = 1$ 
	- No arithmetic to use, stays the 

#### Question 3
A 2-issue extension of MIPS: the first slot of each issue packet must be an arithmetic instruction or a branch, the second a `lw` or `sw`. Instructions in the same packet must be independent. The datapath has all forwarding, but a load needs one instruction (cycle) between it and the use of the loaded value; insert `nop` where no instruction fits. Assume perfect branch prediction; the `bne` must be in the last packet, and `addi` may move above the loads and stores (their offsets get adjusted).

```
1: loop: lw   $t0, 0($s1)
2:       lw   $t1, -4($s1)
3:       addu $t0, $t0, $s2
4:       addu $t1, $t1, $s2
5:       sw   $t0, 0($s1)
6:       sw   $t1, -4($s1)
7:       addi $s1, $s1, -8
8:       bne  $s1, $0, loop
```

Fill in a schedule with as few cycles as possible: write instruction numbers in the slots and leave a slot blank for a `nop`. Then give the CPI (`nop`s do not count as instructions).

**A:**

|CC|ALU or branch|Data transfer|
|---|---|---|
|1|7|1|
|2|nop|2|
|3|3|nop|
|4|4|5|
|5|8|6|
- **CPI:** $5/8=0.625$ 
