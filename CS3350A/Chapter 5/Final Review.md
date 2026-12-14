**Practice based off of**: https://maestrood.github.io/teaching/3350/practice/?t=cpu&p=compare
## Table of Contents

## Parallel Architecture
---
### MESI state tables
#### Question 1
3 cores have private caches kept coherent with MESI, all starting empty (−). For each request to the same block, give every cache's state afterwards, who supplies the data (on a miss, give **all** possible data suppliers), and whether it is a hit.

**A:**

| Request   | P1  | P2  | P3  | Supplier | Hit/miss |
| --------- | --- | --- | --- | -------- | -------- |
| Initially | -   | -   | -   | -        | -        |
| P2 reads  |     | E   |     | Memory   | miss     |
| P2 reads  |     | E   |     | P2       | hit      |
| P1 reads  | S   | S   |     | P1 or P2 | miss     |
| P3 writes | I   | I   | M   | P1 or P2 | miss     |
| P3 reads  | I   | I   | M   | P3       | hit      |
| P3 writes | I   | I   | M   | P3       | hit      |

#### Question 2
3 cores have private caches kept coherent with MESI, all starting empty (−). For each request to the same block, give every cache's state afterwards, who supplies the data (on a miss, give **all** possible data suppliers), and whether it is a hit.

**A:**

| Request   | P1  | P2  | P3  | Supplier | Hit/miss |
| --------- | --- | --- | --- | -------- | -------- |
| Initially | -   | -   | -   | -        | -        |
| P3 reads  |     |     | E   | Memory   | miss     |
| P2 writes |     | M   | I   | P3       | miss     |
| P2 reads  |     | M   | I   | -        | hit      |
| P3 writes |     | I   | M   | P2       | miss     |
| P3 reads  |     | I   | M   | -        | hit      |
| P1 reads  | S   | I   | S   | P3       | miss     |
| P3 writes | I   | I   | M   | -        | hit      |

#### Question 3
4 cores have private caches kept coherent with MESI, all starting empty (−). For each request to the same block, give every cache's state afterwards, who supplies the data (on a miss, give **all** possible data suppliers), and whether it is a hit.

**A:**

| Request   | P1  | P2  | P3  | P4  | Supplier      | Hit/miss |
| --------- | --- | --- | --- | --- | ------------- | -------- |
| Initially | -   | -   | -   | -   | -             | -        |
| P1 reads  | E   |     |     |     | memory        | miss     |
| P2 reads  | S   | S   |     |     | P1            | miss     |
| P3 reads  | S   | S   | S   |     | P1 or P2      | miss     |
| P4 reads  | S   | S   | S   | S   | P1, P2, or P3 | miss     |
| P3 writes | I   | I   | M   | I   |               | hit      |
| P1 reads  | S   | I   | S   | I   | P3            | miss     |
| P3 reads  | S   | I   | S   | I   |               | hit      |

---

### True vs false sharing
A shared-memory multicore processor has three cores, each with a private L1 cache. The caches start empty and are kept coherent with the MESI protocol. Words X1, X2, and X3 are in the same cache block.

For the accesses below, count the cold misses (CM), true sharing misses (TM), false sharing misses (FM), and hits (H). A write to a block the writer already holds is a hit. The Result column is there for your rough work.

| Clock cycle | Processor 1 | Processor 2 | Processor 3 | Result |
| ----------- | ----------- | ----------- | ----------- | ------ |
| 1           |             | Read X3     |             | CM     |
| 2           |             |             | Read X3     | CM     |
| 3           | Read X3     |             |             | CM     |
| 4           |             |             | Read X3     | H      |
| 5           | Write X3    |             |             | H      |
| 6           |             | Read X2     |             | FM     |
| 7           |             | Read X2     |             | H      |
| 8           |             | Read X3     |             | H      |
| 9           |             |             | Read X2     | FM     |
| 10          |             |             | Write X3    | H      |

**A:**
- **Hits (H):** 4
- **False sharing misses (FM):** 1
- **True sharing misses (TM):** 0
- **Cold misses (CM):** 3

#### Question 2
Words `x[0]–x[3]` share one cache block. P1 and P2 have private caches (initially empty) with write-invalidate coherence; a write to a block the writer already holds is a hit. Classify each access.

After a copy is invalidated, its next miss is a _true sharing_ miss if it touches a word the other core wrote since the invalidation, otherwise a _false sharing_ miss.

**A:**
- 5 issues RWITM but false misses since P1 just wrote to `x[1]`
- 6 is a true miss since the P2 just wrote to `x[0]`

| Step | Access           | Result |
| ---- | ---------------- | ------ |
| 1    | P1 writes `x[1]` | CM     |
| 2    | P2 reads `x[2]`  | CM     |
| 3    | P1 reads `x[3]`  | H      |
| 4    | P1 writes `x[1]` | H      |
| 5    | P2 writes `x[0]` | FM     |
| 6    | P1 writes `x[0]` | TM     |

#### Question 3
`x[1]` and `x[2]` are in the same cache block. P1 and P2 (private caches, initially empty, write-invalidate; writing a block you already hold is a hit) perform the accesses below.

How many cold misses, true sharing misses, and false sharing misses occur? The Result column is there for your rough work.

| Time | Access           | Result |
| ---- | ---------------- | ------ |
| 1    | P1 reads `x[1]`  | CM     |
| 2    | P1 reads `x[1]`  | H      |
| 3    | P2 writes `x[1]` | CM     |
| 4    | P1 reads `x[2]`  | FM     |
| 5    | P2 reads `x[1]`  | H      |
| 6    | P2 writes `x[2]` | H      |
**A:**
- **Cold misses:** 2
- **True sharing misses:** 0
- **False sharing misses:** 1

---

### Fix false sharing
#### Question 1
8 threads update an array of doubles (8 bytes each), taking chunks of consecutive elements in turn. Chunk 0 goes to thread 0, chunk 1 to thread 1, and so on, wrapping around after thread 7. Each thread runs on its own core with a private cache, and the caches are kept coherent with MESI (write-invalidate). Cache blocks are 64 bytes, and the array starts at the beginning of a block.

With chunks of 1 element, how many different threads write to each cache block? What is the smallest chunk size, in elements, that keeps any two threads from writing to the same block?

**A:**
- **Threads writing each block:** 8
- **Smallest chunk (elements):** 8

#### Question 2
2 threads update every element of `int a[256]` (4-byte ints). Thread `t` (0 to 1) runs this loop. Each thread runs on its own core with a private cache, and the caches are kept coherent with MESI (write-invalidate). Cache blocks are 64 bytes, and the array starts at the beginning of a block.

```C
for (int i = t; i < 256; i += 2)
    a[i] = f(a[i]);
```

With this loop, how many different threads write to each cache block? Which change to the algorithm gets rid of the false sharing?

**A:**
- **Threads writing each block:** 2
- **Better loop:**
	- [ ] `for (int i = 2 * t; i < 256; i += 2 * 2)`, updating `a[i]` and `a[i + 1]` (pairs of elements, taken in turn)
	- [x] `for (int i = t * 128; i < (t + 1) * 128; i++)` (each thread takes 128 consecutive elements)
	- [ ] `for (int i = 8 * t; i < 256; i += 8 * 2)`, updating `a[i]` to `a[i + 7]` (runs of 8 elements, taken in turn)

#### Question 3
8 threads each update their own counter in this array, which is 128 bytes. Each thread runs on its own core with a private cache, and the caches are kept coherent with MESI (write-invalidate). Cache blocks are 64 bytes, and the array starts at the beginning of a block.

```C
struct counter {
    double sum;
    int n;
    int id;
};
struct counter c[8];   // thread t only updates c[t]
```

How many threads' counters share each cache block? To fix the false sharing by changing the data structure, how many bytes of padding must be added to the end of `struct counter` so each thread's counter is in its own block, and how big is the array then?

**A:**
- **Counters per block:** 4
- **Padding (bytes):** 48
- **Array size after padding (bytes):** $64 \cdot 8 = 2^9 = 512$ 

---

### Data races
#### Question 1
4 threads run `incrAddr` on the same address with no synchronization. `*p` starts at 0.

```C
void incrAddr(int* address) {
    int val = *address;
    val ++;
    *address = val;
}

std::thread t1(incrAddr, p);
std::thread t2(incrAddr, p);
std::thread t3(incrAddr, p);
std::thread t4(incrAddr, p);
```

After all threads are joined, list every value `*p` could hold.

**A:**
- **Possible values:** 1,2,3,4
	 - 1 (t4 updates 0)
	 - 2 (t4 updates 1)
	 - 3 (t4 updates 2)
	 - 4 (t4 updates 3)

#### Question 2
2 threads run `incrAddr` on the same address with no synchronization. `*p` starts at 0.

```C
void incrAddr(int* address) {
    int val = *address;
    val += 5;
    *address = val;
}

std::thread t1(incrAddr, p);
std::thread t2(incrAddr, p);
```

After all threads are joined, list every value `*p` could hold.

**A:**
- **Possible values:** 5, 10
	- 5 (t2 updates 0)
	- 10 (t2 updates 1)

#### Question 3
2 threads run this MIPS code at the same time. The registers hold the same values in every thread, and `Mem[$s0]` is initially 0.
```MIPS
lw   $t0, 0($s0)
addi $t0, $t0, 2
sw   $t0, 0($s0)
```

List every value `Mem[$s0]` could hold after all threads finish.

**A:**
- **Possible values:** 2, 4
	- 2 (in later thread, `$t0` updates 0)
	- 4 (in later thread, `$t0` updates 2, thread 0 ran before) 

