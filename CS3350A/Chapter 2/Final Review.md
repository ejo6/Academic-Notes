**Practice based off of**: https://maestrood.github.io/teaching/3350/practice/?t=cpu&p=compare
## Table of Contents

- [[CS3350A/Chapter 2/Final Review#Everything is a number| Everything is a number]]
	- [[CS3350A/Chapter 2/Final Review#Signed integers| Signed integers]]
	- [[CS3350A/Chapter 2/Final Review#Sign extension and shifts| Sign extension and shifts]]
- [[CS3350A/Chapter 2/Final Review#Gates and Boolean algebra| Gates and Boolean algebra]]
	- [[CS3350A/Chapter 2/Final Review#Gate diagrams| Gate diagrams]]
	- [[CS3350A/Chapter 2/Final Review#Simplifying Boolean Expressions| Simplifying Boolean Expressions]]
	- [[CS3350A/Chapter 2/Final Review#Truth tables and DNF| Truth tables and DNF]]
- [[CS3350A/Chapter 2/Final Review#Combinational Circuits| Combinational Circuits]]
	- [[CS3350A/Chapter 2/Final Review#Addition and overflow| Addition and overflow]]
	- [[CS3350A/Chapter 2/Final Review#MUX and DEMUX (TODO)| MUX and DEMUX (TODO)]]
- [[CS3350A/Chapter 2/Final Review#State Circuits| State Circuits]]
	- [[CS3350A/Chapter 2/Final Review#Flip-flop next state| Flip-flop next state]]
	- [[CS3350A/Chapter 2/Final Review#Clock period| Clock period]]
	- [[CS3350A/Chapter 2/Final Review#Finite state machines| Finite state machines]]

## Everything is a number
--- 
### Signed integers
#### Question 1
What decimal value does the 4-bit two's complement number `0011` represent?

**A:**
- **Decimal:** 3

#### Question 2
What decimal value does the 8-bit **one's complement** number `1100 0111` represent?

**A:**
- **Decimal:** `1100 0111 -> 0011 1000 -> -56` 

#### Question 3
`1001` is a 4-bit two's complement number. Compute its opposite (signed negation), in binary.

**A:**
- **Negation:** `1001 -> 0110 -> 0111 -> -7`

#### Question 4
The same bits can represent different numbers. What is `1110 0000` interpreted as an unsigned integer, and as a two's complement integer?

**A:**
- **Unsigned:** `1110 0000 -> 224`
- **Two's complement:** `1110 0000 -> 0001 1111 -> 0010 0000 -> -64`

--- 
### Sign extension and shifts

#### Question 1
What is `8 << 2`? Give the result in 8-bit binary (include leading 0s) and in decimal.

**A:**
- **8-bit binary:** `0100 0000`
- **Decimal:** 32

#### Question 2
An 8-bit register holds `1010 0011`. What does it hold after an **arithmetic** right shift by 1?

**A:**
- **Result:** `1101 1001`

#### Question 3
What is `-12 >> 2` (an **arithmetic** shift)? Give the result in 8-bit binary (include leading 0s) and in decimal.

**A:**
- **8-bit binary:** `-12 -> 0000 1100 -> 1111 0011 -> 1111 0100 -> 1111 1101`
- **Decimal:** `1111 1101 -> 0000 0010 -> 0000 0011 -> 3`

## Gates and Boolean algebra
--- 
### Gate diagrams
#### Question 1
>[!note] MC done on paper

---
#### Simplifying Boolean Expressions
#### Question 1
>[!note] MC done on paper

---
### Truth tables and DNF
#### Question 1
>[!note] MC done on paper

#### Question 2
>[!note] MC done on paper


## Combinational Circuits
---
### Addition and overflow
#### Question 1
Add `1111 0001` + `1001 1001`, two 8-bit two's complement numbers. Give the result, the last two carry bits, and whether overflow occurs.

**A:**
- **8-bit result:** `1000 1010`
- **c8 (carry out):** 1
- **c7 (carry into the leftmost bit):** 1
- **Overflow:** `c8 XOR c7 = no`

#### Question 2
Add `0011 0111` + `0000 1011`, two 8-bit two's complement numbers. Give the result, the last two carry bits, and whether overflow occurs.

**A:** This is just 55 + 11 = 66
- **8-bit result:** `0100 0010`
- **c8 (carry out):** 0
- **c7 (carry into the leftmost bit):** 0
- **Overflow:** no

---
### MUX and DEMUX (TODO)
#### Question 1
A 1-to-4 demultiplexer gets input x = 1 and control s1 s0 = 01. What is on each of its outputs?

|Output|Value|
|---|---|
|y0||
|y1||
|y2||
|y3||


## State Circuits
---
### Flip-flop next state
#### Question 1
A JK flip-flop starts with Q = 0. Fill in Q and Qnext for each clock cycle; Qnext in one row becomes Q in the next row.

**A:**

| Cycle | Q   | J   | K   | Qnext |
| ----- | --- | --- | --- | ----- |
| 0     | 0   | 0   | 1   | 0     |
| 1     | 0   | 0   | 1   | 0     |
| 2     | 0   | 1   | 1   | 1     |
| 3     | 1   | 1   | 1   | 0     |
| 4     | 0   | 0   | 1   | 0     |

### Question 2
A D flip-flop starts with Q = 1. Fill in Q and Qnext for each clock cycle; Qnext in one row becomes Q in the next row.

| Cycle | Q   | D   | Qnext |
| ----- | --- | --- | ----- |
| 0     | 1   | 0   | 0     |
| 1     | 0   | 0   | 0     |
| 2     | 0   | 1   | 1     |
| 3     | 1   | 1   | 1     |
| 4     | 1   | 1   | 1     |
#### Question 3
A JK flip-flop holds Q = 1. Its inputs are J = 0, K = 1. What is Q after the next clock edge?

**A:**
- **Q after the edge:** 0

---
### Clock period
#### Question 1
Which three factors determine the maximum clock frequency (minimum clock period) of a synchronous circuit? Answer yes or no for each.

**A:**
- **clk-to-q delay:** yes
- **Setup time:** yes
- **Power supply voltage:** no
- **Combinational logic (propagation) delay:** yes
- **Number of registers:** no
- **Number of input bits:** no

#### Question 2
A synchronous circuit has an adder (350 ps) feeding a shifter (300 ps) between two registers, whose clk-to-q delay is 50 ps and setup time 20 ps.

What is the minimum clock period? A register is inserted between the adder and the shifter to pipeline them; what is the minimum clock period now?

**A:** Min. clock period = combinational delay + setup time + clk-to-q
- **Before (ps):**  $350 + 300 + 20 + 50 = 720$ 
- **Pipelined (ps):** $350 + 20 + 50 = 420$ 

#### Question 3
A synchronous circuit must run at 2.5 GHz. Its registers have a clk-to-q delay of 20 ps and a setup time of 40 ps. What is the longest the combinational logic between registers may take?

**A:** Recall $T_{\text{min}} = T_{\text{cq}} + T_{\text{comb}} + T_{\text{su}}$
- **Longest logic delay:** $400 = 20 + 340 + 40$

---
### Finite state machines
#### Question 1

This finite state machine has states 0–3 (encoded as PS1 PS0) and a 1-bit input. Arrows are labelled _input/output_. Complete the truth table.

>[!note] FSM on site

**A:**

| PS1 | PS0 | In  | NS1 | NS0 | Out |
| --- | --- | --- | --- | --- | --- |
| 0   | 0   | 0   | 1   | 0   | 0   |
| 0   | 0   | 1   | 0   | 1   | 1   |
| 0   | 1   | 0   | 1   | 0   | 1   |
| 0   | 1   | 1   | 0   | 1   | 0   |
| 1   | 0   | 0   | 1   | 0   | 0   |
| 1   | 0   | 1   | 1   | 0   | 0   |
| 1   | 1   | 0   | 1   | 0   | 0   |
| 1   | 1   | 1   | 1   | 1   | 1   |
#### Question 2
The schematic shows a state circuit implementing a finite state machine: Q is the current state, x is the input, and y is the output. At the rising edge of the clock, the D flip-flop copies D onto Q.

>[!note] Schematic on site

Complete the state table (transition table).

**A:** Note that $y = \neg x \cdot Q$, $Q_{\text{next}} = (x \oplus Q)$

| x   | Q   | Qnext | y   |
| --- | --- | ----- | --- |
| 0   | 0   | 0     | 0   |
| 0   | 1   | 1     | 1   |
| 1   | 1   | 1     | 0   |
| 1   | 0   | 0     | 0   |

#### Question 3
The schematic shows a state circuit implementing a finite state machine: Q is the current state, x is the input, and y is the output. At the rising edge of the clock, the D flip-flop copies D onto Q.

>[!note] Schematic on site

Complete the state table (transition table).

**A:** Note that $Q_{\text{next}} = x + Q$, $y = \neg(x \cdot Q)$ 

| x   | Q   | Qnext | y   |
| --- | --- | ----- | --- |
| 0   | 0   | 0     | 1   |
| 0   | 1   | 1     | 1   |
| 1   | 0   | 1     | 1   |
| 1   | 1   | 1     | 0   |

