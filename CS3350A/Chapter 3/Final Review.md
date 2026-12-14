**Practice based off of**: https://maestrood.github.io/teaching/3350/practice/?t=cpu&p=compare
## Table of Contents

- [[CS3350A/Chapter 3/Final Review#MIPS| MIPS]]
	- [[CS3350A/Chapter 3/Final Review#Translating C to MIPS| Translating C to MIPS]]
	- [[CS3350A/Chapter 3/Final Review#Tracing MIPS code| Tracing MIPS code]]
	- [[CS3350A/Chapter 3/Final Review#Procedures and the stack| Procedures and the stack]]
	- [[CS3350A/Chapter 3/Final Review#Atomic swap with `ll` and `sc`| Atomic swap with `ll` and `sc`]]
- [[CS3350A/Chapter 3/Final Review#Single-Cycle Datapath| Single-Cycle Datapath]]

## MIPS
---
### Translating C to MIPS
#### Question 1
`x`, `a`, and `b` are in `$s0`, `$s1`, and `$s2`. Fill in the blanks to translate:

`x = (a < b) ? 1 : 0;`

**A:** `slt $s0, $s1, $s2`

#### Question 2
Consider this C code fragment, where `save` is an array of ints and `k` is an int:

`while (save[i] != k) { i += 1; }`

The base address of `save[]` is in `$s0`, `i` is in `$s1`, and `k` is in `$s2`. We translate the C code with the MIPS code below, but instructions (1) and (2) are missing. What are they?

**A:**
```
Loop:   sll  $t1, $s1, 2       # $t1 = i × 4
		add  $t1, $t1, $s0     # address of save[i] is in $t1
		lw   $t0, 0($t1)       # load save[i] into $t0
		addi $t0, $t0, 1
		bne  $t1, $s3, Exit
		j Loop                # goto Loop
Exit: ...
```

#### Question 3
`f`, `g`, and `h` are in `$s0`, `$s1`, and `$s2`. Fill in the blanks to translate:

`f = (g << 2) + (h - 6);`

**A:**
```
sll $t0, $s1, 2
addi $t1, $s2, -6
add $s0, $t0, $t1
```

--- 

### Tracing MIPS code
#### Question 1
Initially `$t0` = 10 and `$t1` = 4 (all other registers are 0). What does `$t1` hold after this code runs? Give the value in decimal.

```
srl $t2, $t1, 3
or $t1, $t1, $t1
sub $t1, $t0, $t2
```
**A:**
- `$t1` =
	- `$t2 = 0000 0100 >> 3 = 0000 0000`
	- `$t1 = 0100 || 0100 = 0100 = 4
	- `$t1 = 10 - 0 =  10`

#### Question 2
A procedure changes `$t5`, `$s5`, `$t7`, `$s6` and calls another procedure with `jal`, which overwrites `$ra`. Following the MIPS register conventions, which of these registers must it save on the stack first and restore before it returns?

**A:** `$t*`  registers are the only ones we should be using as temp
- `$t5`: no
- `$s5`: yes
- `$t7`: no
- `$s6`: yes
- `$ra`: yes

#### Question 3
Fill in the registers to translate this procedure, following the MIPS register conventions.

```C
int calc(int g, int h) {
    return g - h;
}

```

**A:**
```MIPS
calc:   sub  $v0,$a0,$a1 
		jr   $ra
```

---

### Procedures and the stack

#### Question 1
This C function is translated to the MIPS procedure below, following the register conventions (`n` in `$a0`, the result in `$v0`).

```C
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

Two instructions, (1) and (2), are missing. What must they be for the MIPS code to work?

```
fib:    slti $t0, $a0, 2      # $t0 = (n < 2)
		beq  $t0, $zero, rec
		add  $v0, $a0, $zero  # return n
		jr   $ra
rec:    addi $sp, $sp, -12    # room for 3 words
		sw   $ra, 8($sp)      # save the return address
		sw   $a0, 0($sp)      # save n
		addi $a0, $a0, -1     # n - 1
		jal  fib
		sw   $v0, 4($sp)      # save fib(n - 1)
		lw   $a0, 0($sp)      # get n back
		addi $a0, $a0, -2     # n - 2
		jal  fib
		lw   $t0, 4($sp)      # fib(n - 1)
		add  $v0, $v0, $t0
		lw   $ra, 8($sp)      # restore the return address
		addi $sp, $sp, 12     # pop
		jr    $ra
```

#### Question 2
This C function is translated to the MIPS procedure below, following the register conventions (`n` in `$a0`, the result in `$v0`).

```C
int sumTo(int n) {
    if (n <= 0) return 0;
    return n + sumTo(n - 1);
}
```

Two instructions, (1) and (2), are missing. What must they be for the MIPS code to work?

```MIPS
sumTo:  slt  $t0, $zero, $a0    # $t0 = (n > 0)
		bne  $t0, $zero, rec    # n > 0: recurse
		add  $v0, $zero, $zero  # return 0
		jr   $ra
rec:    addi $sp, $sp, -8
		sw   $ra, 4($sp)        # save the return address
		sw   $a0, 0($sp)        # save n
		addi $a0, $a0, -1       # argument n - 1
		jal  sumTo
		lw   $a0, 0($sp)        # restore n
		lw   $ra, 4($sp)        # restore the return address
		addi $sp $sp, 8
		add  $v0, $v0, $a0      # n + sumTo(n - 1)
		jr   $ra
```

#### Question 3
A leaf procedure uses `$s1`, `$s0`. Fill in the blanks so it saves those registers on the stack, in the order shown, from the highest offset down (as in lecture). The restores are not shown.

```MIPS
proc:   addi $sp, $sp, -8
		sw   $s1, 4($sp)
		sw   $s0, 0($sp)
		... # procedure body
		addi $sp, $sp, 8
		jr   $ra
```

---
### Atomic swap with `ll` and `sc`

#### Question 1
Fill in the blanks so this code exchanges the contents of register `$s2` and the memory word Mem\[`$s1`\] in an atomic way.

**A:** 
```MIPS
try:    add  $t0, $zero, $s2
		ll   $t2, 0($s1)
		sc   $t0, 0($s1)
		beq  $t0, $zero, try
		add  $s2, $zero, $t2
```

#### Question 2
Initially `$s2` = 92 and Mem\[`$s0`\] = 45. A core runs this atomic swap:
```MIPS
try: add  $t0, $zero, $s2
     ll   $t1, 0($s0)
     sc   $t0, 0($s0)
     beq  $t0, $zero, try
     add  $s2, $zero, $t1
```

Another core stores 41 to Mem\[`$s0`\] after this core's first `ll` and before its first `sc`. Nothing else touches Mem\[`$s0`\].

What does the first `sc` put in `$t0`? How many times does `ll` run? What are `$s2` and Mem\[`$s0`\] at the end?

**A:** Only trick is that after the first fail, the value in Mem\[$s0\] is different
- `$t0` after the first `sc`: 0
- Times `ll` runs: 2
- `$s2` at the end: 41
- Mem[`$s0`] at the end: 92


## Single-Cycle Datapath
---
### Tracing the datapath
#### Question 1

>[!Note] Image of datapath with numbered wires on site

For `and $t2, $s2, $s1`, list the numbers of all wires that are used and carry a meaningful value. Assume data memory passes wire 13 through to wire 14 when it is not accessed (pass-through).

**A:** 
- **Wires:** 1, 2, 3, 4, 6, 7, 8, 10, 11, 13, 14
	- Every instruction uses 1, 2, 3, 4
	- 6, 7, 8 go through from instruction memory. 
	- 10, 11 go to the ALU to do the bitwise AND 
	- 13 to data memory
	- 14 to write the result back into register `$t2`

#### Question 2
Consider the datapath with control signals from the cheat sheet. Give the value of every control signal (there are 8 control signals) during the execution of the instruction below. Use x for a “don’t care” value (any value is accepted there). Values are the semantic meaning of each control signal (e.g. `ALUCtr = add`).

**A:** 

| Signal   | `lw $t1, 8($s0)` |
| -------- | ---------------- |
| nPC_sel  | +4               |
| RegDst   | rt               |
| RegWr    | write            |
| ExtOp    | signed           |
| ALUSrc   | imm              |
| MemWr    | no-write         |
| MemToReg | Mem              |
| ALUCtr   | add              |

#### Question 3
Consider the datapath with control signals from the cheat sheet. Give the value of every control signal (there are 8 control signals) during the execution of the instruction below. Use x for a “don’t care” value (any value is accepted there). Values are the semantic meaning of each control signal (e.g. `ALUCtr = add`).

**A:**

| Signal   | `beq $t0, $t1, loop` |
| -------- | -------------------- |
| nPC_sel  | branch               |
| RegDst   | x                    |
| RegWr    | no-write             |
| ExtOp    | x                    |
| ALUSrc   | busB                 |
| MemWr    | no-write             |
| MemToReg | x                    |
| ALUCtr   | Equal                |

---
### Single vs multi-cycle clock
#### Question 1
A 4-stage datapath (no memory stage) has these stage times and instruction types:

| Instr. | IF     | ID    | EX     | WB     |
| ------ | ------ | ----- | ------ | ------ |
| R-type | 150 ps | 50 ps | 100 ps | 150 ps |
| Branch | 150 ps | 50 ps | 100 ps | —      |
| Jump   | 150 ps | 50 ps | —      | —      |

What is the minimum clock cycle with single-cycle clocking, and with multi-cycle clocking?

**A:** Recall single-cycle = slowest instruction, multi-cycle = slowest stage
- **Single-cycle:** 450ps (R-type)
- **Multi-cycle:** 150ps (instruction decode)

#### Question 2
A 5-stage datapath's stages take:

|IF|ID|EX|MEM|WB|
|---|---|---|---|---|
|200 ps|250 ps|250 ps|300 ps|50 ps|

A load uses all five stages, so it is the slowest instruction. What is the minimum clock cycle with single-cycle clocking, and with multi-cycle clocking?

Now suppose you want to make the **multi-cycle clock as short as possible**, and you may split one stage into two stages that each take half its time. Which stage should you split, and what is the minimum multi-cycle clock cycle after the split?

**A:**
- **Single-cycle clock:** $200 + 250  +250 + 300 + 50 = 1050ps$
- **Multi-cycle clock:** 300ps
- **Stage to split:** MEM
- **Multi-cycle clock after the split:** 250

#### Question 3
A 4-stage datapath (no memory stage) has these stage times and instruction types:

| Instr. | IF    | ID     | EX     | WB     |
| ------ | ----- | ------ | ------ | ------ |
| R-type | 50 ps | 150 ps | 100 ps | 150 ps |
| Branch | 50 ps | 150 ps | 100 ps | —      |
| Jump   | 50 ps | 150 ps | —      | —      |

What is the minimum clock cycle with single-cycle clocking, and with multi-cycle clocking?

**A:**
- **Single-cycle:** 450
- **Multi-cycle:** 150

---
### CPU control
#### Question 1
Consider the datapath with control signals from the cheat sheet. Give the value of every control signal (there are 8 control signals) during the execution of the instruction below. Use x for a “don’t care” value (any value is accepted there). Values are the semantic meaning of each control signal (e.g. `ALUCtr = add`).

**A:**

| Signal   | `or $s0, $s1, $t0` |
| -------- | ------------------ |
| nPC_sel  | +4                 |
| RegDst   | rt                 |
| RegWr    | write              |
| ExtOp    | zero               |
| ALUSrc   | rt                 |
| MemWr    | no-write           |
| MemToReg | ALU                |
| ALUCtr   | or                 |

#### Question 2
Consider the datapath with control signals from the cheat sheet. Give the value of every control signal (there are 8 control signals) during the execution of the instruction below. Use x for a “don’t care” value (any value is accepted there). Values are the semantic meaning of each control signal (e.g. `ALUCtr = add`).

**A:**

| Signal   | `addi $t0, $t1, -12` |
| -------- | -------------------- |
| nPC_sel  | +4                   |
| RegDst   | rt                   |
| RegWr    | write                |
| ExtOp    | signed               |
| ALUSrc   | imm                  |
| MemWr    | no-write             |
| MemToReg | ALU                  |
| ALUCtr   | add                  |
