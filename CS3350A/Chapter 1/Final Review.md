**Practice based off of**: https://maestrood.github.io/teaching/3350/practice/?t=cpu&p=compare

## Table of Contents

- [[CS3350A/Chapter 1/Final Review#The CPU| The CPU]]
	- [[CS3350A/Chapter 1/Final Review#Effective CPI| Effective CPI]]
	- [[CS3350A/Chapter 1/Final Review#CPU Time| CPU time]]
	- [[CS3350A/Chapter 1/Final Review#Comparing performance| Comparing performance]]
- [[CS3350A/Chapter 1/Final Review#The Memory Hierarchy| The Memory Hierarchy]]
	- [[CS3350A/Chapter 1/Final Review#CPI with memory stalls| CPI with memory stalls]]
	- [[CS3350A/Chapter 1/Final Review#Average memory access time| Average memory access time]]
	- [[CS3350A/Chapter 1/Final Review#Locality| Locality]]
	- [[CS3350A/Chapter 1/Final Review#Cold, conflict, and capacity misses| Cold, conflict, and capacity misses]]
- [[CS3350A/Chapter 1/Final Review#Cache implementations| Cache Implementations]]
	- [[CS3350A/Chapter 1/Final Review#Tag, index, and offset| Tag, index, and offset]]
	-  [[CS3350A/Chapter 1/Final Review#Cache organization|Cache organization]]
	-  [[CS3350A/Chapter 1/Final Review#Simulating a cache (TODO)|Simulating a cache (TODO)]]
	-  [[CS3350A/Chapter 1/Final Review#Counting hits and misses|Counting hit and misses]]
	-  [[CS3350A/Chapter 1/Final Review#Block size trade-offs|Block size trade-offs]]

## The CPU
### Effective CPI
---
#### Question 1 
A program executes the instructions below. How many clock cycles does it take, and what is its effective CPI?

| Class  | Instructions | CPI |
| ------ | ------------ | --- |
| ALU    | 2000         | 5   |
| Load   | 1000         | 1   |
| Store  | 1500         | 4   |
| Branch | 500          | 1   |
**A:** 
- Total Cycles: $2000 \cdot 5 + 1000 \cdot 1 + 1500 \cdot 4 + 500 \cdot 1 = 17,500$
- Effective CPI: $17,500 \div 5000 = 3.5$

#### Question 2
Given the instructions below, their relative frequencies in a program, and the clock cycles each takes on some processor, calculate the effective CPI of the program.

| Operation | Frequency | CPI_i |
| --------- | --------- | ----- |
| ALU       | 30%       | 1     |
| Load      | 20%       | 4     |
| Store     | 20%       | 2     |
| Branch    | 30%       | 5     |
A new processor runs loads twice as fast, but a branch instruction now takes 6 cycles. What is the effective CPI of the same program on the new processor?

**A:**
- Original CPI: $0.3 \cdot 1 + 0.2 \cdot 4 + 0.2 \cdot 2 + 0.3 \cdot 5 =3$ 
- New CPI: $0.3 \cdot 1 + 0.1 \cdot 2 + 0.2 \cdot 2 + 0.3 \cdot 5 =2.9$ 

#### Question 3
A program has the instruction mix below. Suppose branch prediction saves one cycle off the branch time. The instruction count and clock cycle do not change.

| Class  | Frequency | CPI |
| ------ | --------- | --- |
| ALU    | 10%       | 4   |
| Load   | 20%       | 4   |
| Store  | 50%       | 4   |
| Branch | 20%       | 5   |
What is the new effective CPI, and how much faster does the program run?

**A:**
- **New effective CPI:** $0.1 \cdot 4 + 0.2 \cdot 4 + 0.5 \cdot 4 + 0.2 \cdot 4 = 4$  
- **Faster by:** $1 - (4.2 \div 4) = 5\%$  

---
### CPU time

#### Question 1
A processor has a clock cycle time of 400 ps. A program executes 10 million instructions with an average CPI of 3. How many clock cycles does it take, and what is its CPU time in milliseconds?

**A:**
- **Clock cycles (millions):** $10,000,000 \cdot 3 = 30,000,000$ 
- **CPU time (ms):** $30,000,000 \cdot 400 \cdot 10^{-12}\cdot 1000=12$ 

#### Question 2
A processor runs a program of 2 × 10⁹ instructions, with an average CPI of 3, in 4 seconds. What is its clock rate?

**A:**
- **Clock rate (GHz):** 1.5 GHz
	- $\text{CR}=\frac{2 \cdot 10^9 \cdot 3}{4}$ 
	- $\text{CR (GHz)} = 1.5\cdot 10^9 \cdot 10^{-9} = 1.5$ 

#### Question 3
A 2 GHz processor runs a program of 4 × 10⁹ instructions in 4 seconds. What is the average CPI?

**A:**
- **CPI:** $\frac{\left(2\cdot10^{9}\cdot4\right)}{4\cdot10^{9}}= 2$ 

---
### Comparing performance
#### Question 1
Two processors implement the same instruction set and run the same program.

|Processor|Clock rate|CPI|
|---|---|---|
|P1|4 GHz|1|
|P2|2 GHz|1|
Which one is faster, and by what factor?

**A:**
- **Faster processor:** P1 (trivially)
- **Speedup (factor of):** $4 \div 2 = 2$

#### Question 2
Processor P1 runs at 3 GHz with a CPI of 2.5. Processor P2 runs the same program with a CPI of 2. What clock rate does P2 need to match P1's execution time?

**A:**
- **P2 clock rate (GHz):** 2.4
	- $\frac{3}{2.5} = \frac{x}{2}$ 
	- $x = 6 \div 2.5 = 2.4$ 

#### Question 3
Processor P1 runs at 4 GHz with a CPI of 1. Processor P2 runs the same program with a CPI of 3. What clock rate does P2 need to match P1's execution time?

**A:**
- **P2 clock rate (GHz): ** $\frac{4}{1} = \frac{x}{3} \Rightarrow x =12$

## The Memory Hierarchy 
---
### CPI with memory stalls

#### Question 1
A processor has an ideal CPI of 1 and 2% of instructions miss in the cache, each miss costing 100 cycles. The clock rate is doubled, but memory is not faster, so a miss now costs 200 cycles.

What is the new CPI, and how much faster is the new processor?

**A:**
- **New CPI:** 
	- Old CPI: $1 + 0.02 \cdot 100=3$ 
	- New CPI: $1 + 0.02 \cdot 200 = 5$ 
- **Speedup:** $3 \div (5 \div 2)=\frac{6}{5}=1.2$

#### Question 2
A processor has an ideal CPI of 1. The instruction cache misses on 5% of instructions, the data cache misses on 5% of data accesses, and 40% of instructions are loads or stores. Each miss costs 100 cycles.

What is the CPI including memory stalls?

**A:**
- **CPI with stalls:** $1 + (0.4 \cdot 0.05) \cdot 100 + 0.05 \cdot 100=8$ 

#### Question 3
A processor has a $\text{CPI}_\text{ideal}$ of 2 and a 100-cycle miss penalty; 40% of instructions are loads or stores. The instruction cache misses 4% of the time and the data cache 5% of the time.

What is $\text{CPI}_\text{stall}$? What does it become if the data-cache miss rate goes up by 1%?

**A:**
- **$\text{CPI}_\text{stall}$:** $2 + (0.4 \cdot 0.05 + 0.04) \cdot 100 = 8$ 
- **New $\text{CPI}_\text{stall}$:** $2 + (0.4 \cdot 0.06 + 0.04) \cdot 100=8.4$ 

--- 
### Average memory access time

#### Question 1
A cache has a hit time of 1 cycle and a miss penalty of 100 cycles. What miss rate gives an AMAT of 2 cycles?

**A:**
- **Miss rate (%):** $2=1+x\cdot 100 \Rightarrow x=0.01 \Rightarrow x=1\%$  

#### Question 2
Calculate the AMAT given: 250 ps clock cycle, 1 cycle L1 hit time, 4% L1 miss rate, 10 cycle L2 hit time, 5% L2 miss rate, 100 cycle main memory access time.

What is the AMAT without the L2 cache, and with it? Give the second one in ps too.

**A:**
- **With L2 (cycles):** $1 + 0.04 \cdot 100 = 5$ 
- **Without L2 (cycles):** $1+0.04\cdot (10 + 0.05 \cdot 100) = 1.6$
- **With L2 (ps):** $1.6 \cdot 250=400$ 

#### Question 3
What is the formula for the **L1 miss penalty** on a computer with two levels of cache (L1 and L2) in front of main memory?

Type it with terms like L1 hit time, L1 miss rate, and L1 miss penalty (or L2 …), joined with + and × (or *).

**A:**
- **L1 miss penalty =** L2 hit time + L2 miss rate * L2 miss penalty

---
### Locality

#### Question 1
Consider this C code, where `a` is an int array of `n` elements:
```C
int min = a[n - 1];
for (int i = n - 2; i >= 0; i--) {
    int x = a[i];
    if (x < min) min = x;
}
```

For each variable, which kind of locality do its accesses have?

**A:**
- `a[]`:  spatial
- `i`:  temporal
- `x`: temporal
- `min`: temporal

#### Question 2
`a` is a row-major array of INT4 elements with many more than 8 columns, and is cache-aligned. The cache block is 32 bytes and all local variables are in registers. How many cache misses and hits does this loop have?

```C
int i, sum = 0, N = 2048;
for (i = 0; i < N; i++)
    sum += a[i][0];
```

**A:**
- **Misses:** 2048
	- can fit 8 INT4 elements into a 32 byte cache block
	- always just getting the first element of a row, then moving on
	- we cache the first 8 elements of each row, but keep cold missing since we're row aligned
	- so **everything** misses (2048 times )
- **Hits:** 0

#### Question 3
`a` has row-major 8-byte elements and is cache-aligned. The cache block is 32 bytes and all local variables are in registers. How many cache misses and hits does this loop have?

```C
int i, sum = 0, N = 2048;
for (i = 0; i < N; i++)
    sum += a[i];

```

**A:**
- **Misses:** 512
	- can fit 4 elements into a cache block (32/8)
	- we get a cold miss on the first one, then cache `[i:i+4]`
	- so we keep seeing 1 cold miss, then 3 hits
	- 512 misses, 1536 hits
- **Hits:** 1536

---
### Cold, conflict, and capacity misses

#### Question 1
A direct-mapped cache holds 4 blocks of 2 bytes and starts empty. Bytes 0–1 form block 0, bytes 2–3 form block 1, and so on. Block k goes in line k mod 4. Classify each access to the byte addresses below.

| Access | Address | Block (bytes) | Line | Result (A)    |
| ------ | ------- | ------------- | ---- | ------------- |
| 1      | 17      | 8             | 0    | cold miss     |
| 2      | 17      | 8             | 0    | hit           |
| 3      | 13      | 6             | 2    | cold miss     |
| 4      | 1       | 0             | 0    | cold miss     |
| 5      | 16      | 8             | 0    | conflict miss |
| 6      | 0       | 0             | 0    | conflict miss |
| 7      | 19      | 9             | 1    | cold miss     |
| 8      | 1       | 0             | 0    | hit           |

#### Question 2
A direct-mapped cache holds 2 blocks of 4 bytes and starts empty. Bytes 0–3 form block 0, bytes 4–7 form block 1, and so on. The processor accesses these byte addresses in order (the Line and Result columns are there for your rough work).

How many hits, cold misses, and conflict misses occur?

| Access | Address | Block (bytes) | Line (% 2) | Result    |
| ------ | ------- | ------------- | ---------- | --------- |
| 1      | 16      | 4             | 0          | cold miss |
| 2      | 17      | 4             | 0          | hit       |
| 3      | 19      | 4             | 0          | hit       |
| 4      | 17      | 4             | 0          | hit       |
| 5      | 5       | 1             | 1          | cold miss |
| 6      | 17      | 4             | 0          | hit       |
| 7      | 17      | 4             | 0          | hit       |
| 8      | 13      | 3             | 3          | cold miss |
| 9      | 14      | 3             | 3          | hit       |
| 10     | 13      | 3             | 3          | hit       |
**A:**
- **Hits:** 7
- **Cold misses:** 2
- **Conflict misses:** 0

#### Question 3
A direct-mapped cache holds 4 blocks of 4 bytes and starts empty. Bytes 0–3 form block 0, bytes 4–7 form block 1, and so on. The processor accesses these byte addresses in order (the Line and Result columns are there for your rough work).

How many hits, cold misses, and conflict misses occur?

| Access | Address | Block (bytes) | Line (% 4) | Result    |
| ------ | ------- | ------------- | ---------- | --------- |
| 1      | 35      | 8             | 0          | cold miss |
| 2      | 33      | 8             | 0          | hit       |
| 3      | 35      | 8             | 0          | hit       |
| 4      | 33      | 8             | 0          | hit       |
| 5      | 35      | 8             | 0          | hit       |
| 6      | 32      | 8             | 0          | hit       |
| 7      | 27      | 6             | 2          | cold miss |
| 8      | 16      | 4             | 0          | cold miss |
| 9      | 17      | 4             | 0          | hit       |
| 10     | 7       | 1             | 1          | cold miss |

**A:**
- **Hits:** 6
- **Cold misses:** 4
- **Conflict misses:** 0

## Cache Implementations
--- 
### Tag, index, and offset

#### Question 1
A 2 KiB 2-way set-associative cache has 32-byte blocks. Addresses are 16 bits and refer to bytes. How many bits are used for the offset, index, and tag?

- **Offset bits:** 5 
	- $2^5$ bytes per block
- **Index bits:** 5
	- $2^{11} \div 2^5 = 2^6=64$ blocks
	- 2 way so $2^6 \div 2 = 2^5=32$ sets
	- Offset = 5 bits (from the 32 sets)
- **Tag bits:** 6
	- $16 - 5 - 5 = 6$ 

#### Question 2
A direct-mapped cache uses 12-bit byte addresses: a 8-bit tag, a 3-bit index, and a 1-bit offset. It starts empty. For each address in order, write its tag, index, and offset bits and say whether it hits.

| Address | Tag (A)  | Index (A) | Offset (A) | Hit/miss (A) |
| ------- | -------- | --------- | ---------- | ------------ |
| `0xCCE` | 11001100 | 111       | 0          | miss         |
| `0x913` | 10010001 | 001       | 1          | miss         |
| `0x912` | 10010001 | 001       | 0          | hit          |
| `0x91B` | 10010001 | 101       | 1          | miss         |
| `0x113` | 00010001 | 001       | 1          | miss         |
| `0xCCF` | 11001100 | 111       | 1          | hit          |

#### Question 3
A direct-mapped cache uses 12-bit byte addresses: a 8-bit tag, a 3-bit index, and a 1-bit offset. It starts empty. For each address in order, write its tag, index, and offset bits and say whether it hits.

| Address | Tag (A)  | Index (A) | Offset (A) | Hit/miss (A) |
| ------- | -------- | --------- | ---------- | ------------ |
| `0x31B` | 00110001 | 101       | 1          | miss         |
| `0x31B` | 00110001 | 101       | 1          | hit          |
| `0x31A` | 00110001 | 101       | 0          | hit          |
| `0x3C8` | 00111100 | 100       | 0          | miss         |
| `0x514` | 01010001 | 010       | 0          | miss         |
| `0xAEC` | 10101110 | 110       | 0          | miss         |
#### Question 4
A 32-bit machine has a direct-mapped cache holding 2048 words (1 word = 4 bytes). Each block holds 8 words. Addresses refer to bytes. How long are the tag, set index, and block offset?

**A:**
Recall: $$ b = \log_2(B), \quad R = \frac{C}{B \times N}, \quad s = \log_2(R), \quad t = m - s - b $$
- **Tag bits:** $t=32-8-5=19$ 
- **Index bits:** $R = \frac{2^{11}}{2^3}=2^8,\ s=log_2(2^8)=8$
- **Offset bits:** $b=log_2(32)=5$ 

#### Question 5
A 16 KiB 8-way set-associative cache has 16-byte blocks. Addresses are 32 bits and refer to bytes. How many bits are used for the offset, index, and tag?

**A:**
Note that 16 KiB $= 2^4 \cdot 2^{10},\ C=2^{14}$ bytes
- **Tag bits:** $t = 32 - 4 - 7 = 21$ 
- **Index bits:** $R = \frac{2^{14}}{2^4 \cdot 2^3},\ s=log_2(2^7) = 7$
- **Offset bits:** $b= log_2(16) = 4$

#### Question 6
A 1 KiB direct-mapped cache has 32-byte blocks. Addresses are 16 bits and refer to bytes. How many bits are used for the offset, index, and tag?

**A:**
Note that 1 KiB = $2^{10}$ bytes 
- **Tag bits:** $t = 16 - 5 - 5 = 6$ 
- **Index bits:** $R = \frac{2^{10}}{2^5} = 2^5,\ s = log_2(32) = 5$
- **Offset bits:** $b = log_2(32) = 5$ 

--- 

### Cache organization
#### Question 1
A CPU has a single cache: byte-addressable memory, 32-bit addresses, 32-bit words, 4 words per block (cache line), and 2⁷ cache lines; it is 2-way set associative. What is the capacity of this cache in bytes?

**A:**
Recall: $C = R \cdot B \cdot N$
- **Capacity (bytes):** $C = 2^7 \cdot 2^2 \cdot 2^2 =2^{11}$

#### Question 2
A cache holds C = 16 KiB with B = 64-byte blocks, and addresses are m = 32 bits. Fill in the number of sets R, the lines per set N (also the number of tag comparisons per lookup), and the set-index and tag sizes for each organization.

**A:**
Recall: $C = R \cdot B \cdot N$, $N = \frac{C}{R\cdot B}$ 

| Organization          | Sets R | Lines per set N | Index bits s | Tag bits t |
| --------------------- | ------ | --------------- | ------------ | ---------- |
| Direct-mapped         | 256    | 1               | 8            | 32         |
| 2-way set associative | 128    | 2               | 7            | 19         |
| Fully associative     | 1      | 256             | 0            | 26         |

#### Question 3
A 512-byte 4-way set associative cache has 16-byte blocks and 32-bit addresses. Its size and block size stay fixed while its associativity doubles to 8-way set associative. Give the number of sets and the tag size, before and after.

**A:**
- **Sets before:** $R = \frac{2^9}{2^4\cdot 2^2} = 2^3 = 8$ 
- **Tag bits before:** $t = 32 - 3 - 4 = 20$ 
- **Sets after:** $R = \frac{2^9}{2^4\cdot 2^3} = 2^2 = 4$ 
- **Tag bits after:** $t = 32 - 2 - 4 = 26$ 

--- 

### Simulating a cache (TODO)
#### Question 1
Consider a 2-way set-associative cache with 2-byte blocks and a capacity of 8 bytes (2 sets), using LRU replacement. It starts empty. Bytes 0–1 form block 0, bytes 2–3 form block 1, and so on. These byte addresses are accessed in order:

|Access|1|2|3|4|5|6|7|8|9|10|11|12|13|14|15|16|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|Address|10|10|9|5|11|1|4|11|11|5|3|8|11|7|9|10|

Fill in the cache **at the end**: write the byte addresses held in each line (lines and bytes in any order; leave unused lines blank). Then list the addresses that hit, over all 16 accesses (an address that hits twice is listed twice).

**A:**

| Set | byte 0 | byte 1 |
| --- | ------ | ------ |
| 0   |        |        |
|     |        |        |
| 1   |        |        |
|     |        |        |

----

### Counting hits and misses

#### Question 1
A CPU has a single cache: 32-bit words, 8 words per block (cache line), 2⁶ cache lines, direct-mapped. C arrays are row-major and an int takes one word.

This function is called with `M` = 2⁵ and `N` = 2⁵. The variables `M`, `N`, `i`, `j`, `sum` are kept in registers, so only array elements go through the cache, and the cache starts empty.
```C
int sumarray(int a[][32], int M, int N) {
    int i, j, sum = 0;
    for (i = 0; i < M; i++)
        for (j = 0; j < N; j++)
            sum += a[j][i];
    return sum;
}
```

What is the cache miss rate of this function call?

**A:**
- We're going down a column so 100% miss

#### Question 2
Consider a CPU with a single direct-mapped cache: byte-addressable memory, 32-bit addresses, 32-bit words, 2 words per cache line, and 2⁶ cache lines. The cache starts empty, and these byte addresses are accessed in order. The table gives the tag, index and offset of each address.

Fill in the Hit/Miss column, then give the cache miss rate.

| Address | Tag                          | Index   | Offset | Hit/Miss |
| ------- | ---------------------------- | ------- | ------ | -------- |
| 707     | 000 0000 0000 0000 0000 0001 | 01 1000 | 011    | Miss     |
| 707     | 000 0000 0000 0000 0000 0001 | 01 1000 | 011    | Hit      |
| 141     | 000 0000 0000 0000 0000 0000 | 01 0001 | 101    | Miss     |
| 193     | 000 0000 0000 0000 0000 0000 | 01 1000 | 001    | Miss     |
| 195     | 000 0000 0000 0000 0000 0000 | 01 1000 | 011    | Hit      |
| 16      | 000 0000 0000 0000 0000 0000 | 00 0010 | 000    | Miss     |
| 710     | 000 0000 0000 0000 0000 0001 | 01 1000 | 110    | Miss     |
| 710     | 000 0000 0000 0000 0000 0001 | 01 1000 | 110    | Hit      |
| 653     | 000 0000 0000 0000 0000 0001 | 01 0001 | 101    | Miss     |
| 651     | 000 0000 0000 0000 0000 0001 | 01 0001 | 011    | Hit      |

**A:**
- **Miss rate:** $3/10=30\%$

--- 
### Block size trade-offs
#### Question 1
A direct-mapped cache holds 4096 bytes in 8-byte blocks. The block size doubles to 16 bytes, and the capacity stays the same.

How many lines does the cache have after the change? If the block size keeps growing until it is a large fraction of the cache, which kind of miss goes up?

**A:**
- **Lines after:** $2^{12} / 2^4 = 2^8=256$ 
- **Miss that goes up:** Capacity misses

#### Question 2
A direct-mapped cache holds 512 bytes and starts empty. A loop reads every element of `int a[256]` in order, twice (two passes), and nothing else goes through the cache. The array starts at the beginning of a block, and an int is 4 bytes.

What is the miss rate with 8-, 16-, and 32-byte blocks?

**A:**
- **8-byte blocks:** Can hold 2 ints, $128/512 = 25\%$ 
- **16-byte blocks:** Can hold 4 ints $64/512 = 12.5\%$
- **32-byte blocks:** $6.75\%$ 



