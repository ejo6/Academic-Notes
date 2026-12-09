## Table of Contents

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
