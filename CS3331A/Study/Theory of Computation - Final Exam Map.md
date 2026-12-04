
This note ties the whole course into one map: every machine model, the grammar that generates the same class, how to convert between them, how to prove a language is (or is not) in a class, and how reductions push undecidability around. Use [[#1. The Big Picture]] as the index and jump to each section from there.

> [!tip] How to use this note
> For any exam question, first ask **"which class am I in?"** ([[#1. The Big Picture]]), then **"am I proving membership or non-membership?"** ([[#8. Proof Technique Cheat Sheet]]). Nearly every question is one of: build a machine/grammar, convert one model into another, use pumping/closure to show non-membership, or reduce to show undecidability.

---

## 1. The Big Picture

### 1.1 The Hierarchy

Each box is strictly contained in the one around it. Every inclusion is **proper**: there is a language in the outer class that is not in the inner one (see [[#1.3 Separating Examples]]).

```mermaid
flowchart TB
  subgraph ALL["All languages over Sigma* (uncountably many)"]
    subgraph RE["Turing-recognizable / RE - TM, unrestricted grammar (Type 0)"]
      subgraph DEC["Decidable / recursive - TM that always halts"]
        subgraph CSL["Context-sensitive - LBA, CSG (Type 1)"]
          subgraph CFL["Context-free - NPDA, CFG (Type 2)"]
            subgraph DCFL["Deterministic CF - DPDA, LR(k) grammars"]
              subgraph REG["Regular - DFA = NFA = eps-NFA = regex = regular grammar (Type 3)"]
                FIN["Finite languages"]
              end
            end
          end
        end
      end
    end
  end
```

> [!note] co-RE
> Off to the side of the hierarchy sits **co-RE**: languages whose *complement* is recognizable. The key identity is
> $$\text{Decidable} = \text{RE} \cap \text{co-RE}$$
> That is, $L$ is decidable iff both $L$ and $\overline{L}$ are recognizable (run both recognizers in parallel; one must halt). Languages like $\overline{A_{TM}}$ and $EQ_{TM}$ live outside RE entirely.

### 1.2 Machine / Grammar / Language Correspondence

| Chomsky type | Language class | Machine | Grammar rule shape | Memory |
|---|---|---|---|---|
| 3 | Regular | DFA, NFA, $\varepsilon$-NFA, (min DFA), 2DFA | Right-linear: $A \to aB \mid a \mid \varepsilon$ (or all left-linear) | Finite states only |
| - | Deterministic CF | DPDA | LR(k) grammars | Stack, no guessing |
| 2 | Context-free | (N)PDA | $A \to \gamma$, $\gamma \in (V\cup\Sigma)^{*}$ | One stack (LIFO) |
| 1 | Context-sensitive | LBA (TM restricted to input length) | $\alpha A \beta \to \alpha\gamma\beta$, $\gamma \ne \varepsilon$ (equiv. non-contracting $\lvert\text{lhs}\rvert \le \lvert\text{rhs}\rvert$) | Tape of size $O(n)$ |
| - | Decidable | TM that halts on every input | (no standard grammar class) | Unbounded tape, always halts |
| 0 | Turing-recognizable | TM (any variant) | Unrestricted: $\alpha \to \beta$, $\alpha \ne \varepsilon$ | Unbounded tape |

> [!info] Determinism vs nondeterminism - where it matters
> | Model | Does nondeterminism add power? |
> |---|---|
> | Finite automata | **No.** NFA = DFA (but up to $2^n$ states blowup) |
> | Pushdown automata | **Yes.** DPDA $\subsetneq$ NPDA (e.g. even palindromes $ww^R$ need guessing the middle) |
> | LBA | **Unknown** (the open "LBA problem") |
> | Turing machines | **No.** NTM = DTM (exponential time slowdown, but same languages) |
>
> This is a favourite short-answer question.

### 1.3 Separating Examples

Memorize one canonical witness for each strict inclusion. They are also the go-to "known" languages for closure arguments.

| Inclusion | Witness language | Why it separates |
|---|---|---|
| Finite $\subsetneq$ Regular | $a^{*}$ | Infinite but trivially a DFA |
| Regular $\subsetneq$ DCFL | $\{a^n b^n \mid n \ge 0\}$ | Needs counting; a DPDA pushes $a$'s, pops on $b$'s |
| DCFL $\subsetneq$ CFL | $\{ww^R\}$ or $\{a^ib^jc^k \mid i=j \text{ or } j=k\}$ | Must guess the midpoint / which branch |
| CFL $\subsetneq$ CSL | $\{a^n b^n c^n\}$, $\{ww \mid w \in \Sigma^{*}\}$ | One stack can only match one pair |
| CSL $\subsetneq$ Decidable | Diagonal construction over LBAs | Rarely asked beyond "it exists" |
| Decidable $\subsetneq$ RE | $A_{TM}$, $HALT_{TM}$ | Recognizable by simulation, undecidable by diagonalization |
| RE $\subsetneq$ All | $\overline{A_{TM}}$, $E_{TM}$, $EQ_{TM}$ | Complement of an RE-but-undecidable language is not RE |

> [!note] Why some languages must be unrecognizable (counting argument)
> TMs can be encoded as finite strings, so there are **countably** many TMs. The set of all languages $\mathcal{P}(\Sigma^{*})$ is **uncountable** (Cantor's diagonal). So almost every language has no TM at all. $\overline{A_{TM}}$ is just a concrete example.

---

## 2. Regular Languages

### 2.1 Models

- **DFA** $M = (Q, \Sigma, \delta, q_0, F)$, $\delta: Q \times \Sigma \to Q$. Exactly one transition per symbol per state (a missing transition implicitly goes to a dead/trap state).
- **NFA** $\delta: Q \times \Sigma_\varepsilon \to \mathcal{P}(Q)$. Accepts if *some* branch ends in $F$.
- **$\varepsilon$-NFA** - NFA with $\varepsilon$-moves. Same power; just convenient for building from regex.
- **Minimal DFA (MDFA)** - the DFA with the fewest states for $L$. **Unique up to renaming of states.** Its state count = number of Myhill-Nerode classes.
- **Regular expressions** - built from $\emptyset, \varepsilon, a$ using $\cup$, concatenation, $^{*}$.
- **Regular grammars** - right-linear ($A \to aB \mid a \mid \varepsilon$) or left-linear. Mixing left- and right-linear rules can produce non-regular languages.
- **Also equivalent (in case they show up):** 2-way DFAs, DFAs with multiple start states, and Mealy/Moore machines (these are transducers that produce output rather than recognizers, but they are still finite-state and convertible to one another).

### 2.2 Conversion Map

```mermaid
flowchart LR
  RX["Regex"] -->|"Thompson construction"| EN["eps-NFA"]
  EN -->|"eps-closure elimination"| N["NFA"]
  N -->|"Subset construction (up to 2^n states)"| D["DFA"]
  EN -->|"Subset construction with eps-closure"| D
  D -->|"Minimization (table filling / Hopcroft)"| M["Minimal DFA"]
  D -->|"Already is one"| N
  N -->|"GNFA state elimination"| RX
  D -->|"GNFA state elimination"| RX
  RG["Right-linear grammar"] -->|"A -> aB becomes A --a--> B"| N
  N -->|"q --a--> r becomes Q -> aR"| RG
```

#### Regex to $\varepsilon$-NFA (Thompson)

Build inductively; each piece has one start and one accept state.
- $a$: two states with an $a$-edge.
- $R_1 \cup R_2$: new start with $\varepsilon$-edges to both starts.
- $R_1 R_2$: $\varepsilon$-edges from accepts of $R_1$ to start of $R_2$.
- $R^{*}$: new start state that is **also accepting** (to accept $\varepsilon$), $\varepsilon$ to old start, $\varepsilon$ from old accepts back to old start.

> [!warning] Star pitfall
> Do not just make the old start state accepting for $R^{*}$. If edges lead back into the old start, this can accept extra strings. Always add a fresh start state.

#### NFA to DFA (Subset Construction)

1. DFA start state $= E(\{q_0\})$, the $\varepsilon$-closure of the NFA start.
2. $\delta'(S, a) = E\left(\bigcup_{q \in S} \delta(q, a)\right)$.
3. A DFA state $S$ is accepting iff $S \cap F \ne \emptyset$.
4. Only build subsets that are **reachable** - usually far fewer than $2^n$.

**Worked example** - strings over $\{0,1\}$ ending in $01$.

NFA (guesses when the final $01$ starts):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> q0
  q0 --> q0: 0,1
  q0 --> q1: 0
  q1 --> q2: 1
  q2 --> [*]
```

DFA from subset construction (only 3 reachable subsets):

```mermaid
stateDiagram-v2
  direction LR
  [*] --> A
  A: set q0
  B: set q0,q1
  C: set q0,q2 - accept
  A --> B: 0
  A --> A: 1
  B --> B: 0
  B --> C: 1
  C --> B: 0
  C --> A: 1
  C --> [*]
```

> [!info] When the blowup is real
> "The $n$-th symbol from the end is 1" has an $(n+1)$-state NFA but every DFA needs $2^n$ states (it must remember the last $n$ symbols). This is the standard example that the exponential bound is tight.

#### DFA / NFA to Regex (GNFA State Elimination)

1. Add a new start state with $\varepsilon$ to the old start, and a new single accept state with $\varepsilon$ from all old accepts.
2. Merge parallel edges into a union.
3. Rip out states one at a time. For each pair $q_i \to q_{rip} \to q_j$ relabel:
$$q_i \xrightarrow{\;R_1 (R_2)^{*} R_3 \;\cup\; R_4\;} q_j$$
where $R_1 = $ edge $i \to rip$, $R_2 = $ self-loop on $rip$, $R_3 = $ edge $rip \to j$, $R_4 = $ existing edge $i \to j$.
4. When only start and accept remain, the label is the regex.

Heuristic: rip out states with the fewest in/out edges first; it keeps the regex shorter.

#### DFA Minimization

1. Delete unreachable states.
2. **Table filling:** mark every pair $(p,q)$ where exactly one is accepting. Repeatedly mark $(p,q)$ if for some $a$, $(\delta(p,a), \delta(q,a))$ is marked. Stop when nothing changes.
3. Unmarked pairs are **equivalent**; merge them.

Equivalent approach: **partition refinement** - start with $\{F, Q \setminus F\}$ and split blocks whose members go to different blocks on some symbol (Hopcroft's algorithm does this in $O(n \log n)$).

> [!tip] Minimization doubles as an equivalence test
> Two DFAs recognize the same language iff their minimal DFAs are isomorphic. Alternatively check $L(M_1) \,\triangle\, L(M_2) = \emptyset$ with a product construction.

### 2.3 Myhill-Nerode Theorem

Define $x \equiv_L y$ iff for every suffix $z$: $xz \in L \iff yz \in L$ ("no suffix can tell them apart").

$$L \text{ is regular} \iff \equiv_L \text{ has finitely many classes}$$

and the number of classes equals the number of states of the minimal DFA.

- **To prove non-regularity:** exhibit an infinite set of strings that are pairwise distinguishable. For $\{a^nb^n\}$: the strings $a^i$ and $a^j$ ($i\ne j$) are distinguished by $z = b^i$.
- **To prove a DFA is minimal:** show its states correspond to pairwise distinguishable strings.

Often cleaner than the pumping lemma, and it gives exact state lower bounds.

### 2.4 Closure Properties

Regular languages are closed under essentially everything:

| Operation | Construction |
|---|---|
| Union | Product DFA (accept if either), or NFA with $\varepsilon$ to both |
| Intersection | Product DFA: states $Q_1 \times Q_2$, accept if both |
| Complement | **DFA only:** swap $F$ and $Q\setminus F$ (the DFA must be complete, with its dead state included) |
| Difference | $L_1 \cap \overline{L_2}$ |
| Concatenation, star | NFA constructions (as in Thompson) |
| Reversal | Reverse every edge, swap start and accept (via a new start with $\varepsilon$) |
| Homomorphism, inverse homomorphism | Replace symbols by strings / simulate $h(a)$ on the DFA |
| Quotient $L/R$ | Change the accept set |

> [!warning] Complementing an NFA by swapping accept states is wrong
> An NFA accepts if *some* branch accepts; swapping gives "some branch rejects", which is not the complement. Determinize first.

### 2.5 Decision Problems (all decidable)

$A_{DFA}$ (membership), $E_{DFA}$ (emptiness: is an accept state reachable?), $ALL_{DFA}$, $EQ_{DFA}$, finiteness (is there a reachable cycle that can reach an accept state?). This is why regular languages are "the easy class".

---

## 3. Context-Free Languages

### 3.1 Models

- **CFG** $G = (V, \Sigma, R, S)$, rules $A \to \gamma$.
- **PDA** $\delta: Q \times \Sigma_\varepsilon \times \Gamma_\varepsilon \to \mathcal{P}(Q \times \Gamma_\varepsilon)$. Nondeterministic by default.
  - Acceptance by **final state** and by **empty stack** are equivalent for NPDAs.
- **DPDA** - at most one move per configuration. Strictly weaker. (For DPDAs, empty-stack acceptance is even weaker than final-state acceptance.)
- **Normal forms:**
  - **Chomsky (CNF):** $A \to BC$, $A \to a$, plus $S \to \varepsilon$ only if needed. Every derivation of $w$ has exactly $2\lvert w\rvert - 1$ steps.
  - **Greibach (GNF):** $A \to a\,B_1 \cdots B_k$. Each step consumes one terminal; maps neatly to a PDA with no $\varepsilon$-input moves.

### 3.2 Conversion Map

```mermaid
flowchart LR
  G["CFG"] -->|"Top-down: expand variables on stack, match terminals"| P["PDA"]
  P -->|"A_pq triple construction"| G
  G -->|"5-step CNF algorithm"| C["CNF grammar"]
  C -->|"CYK dynamic programming O(n^3)"| MEM["Membership decision"]
  G -->|"Eliminate left recursion etc."| GN["GNF grammar"]
  GN -->|"One state PDA, no eps input"| P
  P -->|"Product with DFA"| PI["PDA for L intersect R"]
```

#### CFG to PDA

Three-state PDA: push $S\$$; then loop:
- top is a variable $A$: nondeterministically replace it with the RHS of some rule $A \to \gamma$ (push $\gamma$ reversed so the leftmost symbol is on top);
- top is a terminal $a$: read $a$ from input and pop it;
- top is $\$$: go to accept.

The PDA is literally guessing a **leftmost derivation**.

#### PDA to CFG

First normalize the PDA: single accept state, empties its stack before accepting, every transition either pushes or pops exactly one symbol (never both, never neither). Then create a variable $A_{pq}$ meaning "strings that take $p$ with empty stack to $q$ with empty stack":
- $A_{pq} \to a\,A_{rs}\,b$ if $p$ reads $a$ and pushes $t$ going to $r$, and $s$ reads $b$ and pops $t$ going to $q$;
- $A_{pq} \to A_{pr}A_{rq}$ for all $r$ (stack empties somewhere in the middle);
- $A_{pp} \to \varepsilon$.

Start variable is $A_{q_0, q_{accept}}$. Mostly asked as "describe the idea", not run by hand.

#### CFG to CNF (order matters)

1. **New start** $S_0 \to S$ (so the start never appears on a RHS).
2. **Remove $\varepsilon$-rules** $A \to \varepsilon$: for every rule containing $A$, add copies with $A$ deleted (every combination).
3. **Remove unit rules** $A \to B$: replace with $A \to \gamma$ for every $B \to \gamma$.
4. **Remove useless symbols** (non-generating, then unreachable) - optional but tidy.
5. **Fix the shape:** replace terminals in long rules with $U_a \to a$; split $A \to B_1B_2\cdots B_k$ into a chain of binary rules.

### 3.3 Ambiguity

A grammar is **ambiguous** if some string has two different parse trees (equivalently, two leftmost derivations). Some CFLs are **inherently ambiguous**: every grammar for them is ambiguous, e.g. $\{a^ib^jc^k \mid i = j \text{ or } j = k\}$ (strings like $a^nb^nc^n$ have two derivations no matter what). Deciding whether a CFG is ambiguous is **undecidable** (reduction from [[#6.5 Post Correspondence Problem]]).

Practical context: compilers need unambiguous (usually LR/LL, hence deterministic) grammars; precedence and associativity are encoded by layering variables (expr / term / factor).

### 3.4 Closure Properties

| Operation | CFL | DCFL |
|---|---|---|
| Union | Yes ($S \to S_1 \mid S_2$) | **No** |
| Concatenation | Yes ($S \to S_1S_2$) | No |
| Star | Yes ($S \to SS_1 \mid \varepsilon$) | No |
| Intersection | **No** | No |
| Intersection with regular | **Yes** (PDA $\times$ DFA product) | Yes |
| Complement | **No** | **Yes** |
| Reversal, homomorphism, inverse homomorphism | Yes | Reversal/homomorphism: no |

> [!example] Why CFLs are not closed under intersection or complement
> $L_1 = \{a^nb^nc^m\}$ and $L_2 = \{a^mb^nc^n\}$ are both CF, but $L_1 \cap L_2 = \{a^nb^nc^n\}$ is not.
> Complement follows by De Morgan: if CFLs were closed under complement, $L_1 \cap L_2 = \overline{\overline{L_1} \cup \overline{L_2}}$ would be CF.

> [!tip] Using "intersection with regular" to kill a language
> To show $L = \{w \in \{a,b,c\}^{*} : \#_a = \#_b = \#_c\}$ is not CF: if it were, $L \cap a^{*}b^{*}c^{*} = \{a^nb^nc^n\}$ would be CF. Contradiction. This is usually much faster than pumping $L$ directly.
>
> Same trick for "DCFL vs CFL": DCFLs are closed under complement, so if $\overline{L}$ is not CF then $L$ is not a DCFL.

### 3.5 Decision Problems

| Problem | Decidable? | Why |
|---|---|---|
| $A_{CFG}$ (membership) | Yes | CNF + check all derivations of length $2n-1$, or CYK in $O(n^3)$ |
| $E_{CFG}$ (emptiness) | Yes | Mark generating variables bottom-up; is $S$ marked? |
| Finiteness | Yes | Cycle in the dependency graph of useful variables |
| $ALL_{CFG}$ ($L(G) = \Sigma^{*}$?) | **No** | Computation histories (see [[#6.4 Computation Histories]]) |
| $EQ_{CFG}$ | **No** | $ALL_{CFG} \le_m EQ_{CFG}$ |
| Ambiguity | **No** | From PCP |
| $L(G_1) \cap L(G_2) = \emptyset$? | **No** | From PCP |
| Is $L(G)$ regular? | **No** | |

> [!note] Every CFL is decidable
> Because $A_{CFG}$ is decidable, each fixed CFL has a decider. This is why CFL sits inside "Decidable" in the hierarchy. Do not confuse this with $A_{CFG}$ itself, which is a *language of (grammar, string) pairs*.

---

## 4. Context-Sensitive Languages and LBAs

- **LBA:** a TM whose head never leaves the portion of tape holding the input (end markers). Recognizes exactly the CSLs.
- **CSG:** non-contracting rules, so a derivation never shrinks. Hence membership is decidable (only finitely many sentential forms of length $\le \lvert w\rvert$).
- **Number of configurations** of an LBA on input length $n$ is $q \cdot n \cdot g^n$. If it runs longer than that, it is looping. This finite bound is why $A_{LBA}$ is **decidable**.
- $E_{LBA}$ is **undecidable** (an LBA can check whether its input is an accepting computation history of $M$ on $w$).
- CSLs are closed under union, intersection, concatenation, star, **and complement** (Immerman-Szelepcsenyi theorem).

---

## 5. Turing Machines

### 5.1 Definitions

A TM $M = (Q, \Sigma, \Gamma, \delta, q_0, q_{acc}, q_{rej})$ with $\delta: Q \times \Gamma \to Q \times \Gamma \times \{L, R\}$. On an input it can **accept**, **reject**, or **loop forever**.

- $L$ is **Turing-recognizable (RE)** if some TM accepts exactly the strings in $L$ (may loop on strings not in $L$).
- $L$ is **decidable (recursive)** if some TM accepts strings in $L$ and **rejects** everything else (always halts).
- Equivalent to RE: **enumerable** by an enumerator (a TM that prints all strings of $L$, possibly with repeats, in any order). Decidable iff enumerable in lexicographic (shortlex) order.

### 5.2 Equivalent Variants (Robustness)

All of these recognize exactly the RE languages, which is the evidence behind the **Church-Turing thesis** ("algorithm" = TM):

| Variant | Simulation idea |
|---|---|
| Multi-tape TM | One tape with $k$ tracks, marked virtual heads; $O(t^2)$ slowdown |
| Nondeterministic TM | **BFS** over the computation tree (DFS can get stuck on an infinite branch); exponential slowdown |
| Stay-put / two-way infinite tape | Trivial simulations |
| Enumerators | Run $M$ on $s_1,\dots,s_i$ for $i$ steps, for $i = 1,2,\dots$ (dovetailing) |
| PDA with **two stacks** | Two stacks = tape left/right of the head |
| Queue automaton | Rotate the queue to reach any cell |
| 2-counter machine | Encode stacks as numbers |
| Unrestricted grammars | TM searches derivations; grammar simulates the TM backwards |
| Lambda calculus, general recursive functions, most programming languages | Church-Turing thesis |

> [!info] Intuition for the jump from PDA to TM
> One stack can only be read destructively in LIFO order. A second stack (or a queue) lets you get the data back without losing it, which is exactly what a tape gives you. That single upgrade crosses from "context-free" all the way to "everything computable".

### 5.3 Closure Properties

| Operation | Decidable | RE |
|---|---|---|
| Union, intersection | Yes | Yes (union: run in parallel, not one after the other) |
| Concatenation, star | Yes | Yes (nondeterministically guess the split) |
| Complement | **Yes** (swap accept/reject) | **No** |

### 5.4 The Universal TM and $A_{TM}$

$U$ on input $\langle M, w\rangle$ simulates $M$ on $w$. So
$$A_{TM} = \{\langle M, w\rangle : M \text{ accepts } w\}$$
is **recognizable** (by $U$) but **not decidable**.

**Diagonalization proof.** Suppose $H$ decides $A_{TM}$. Build $D$: on input $\langle M \rangle$, run $H$ on $\langle M, \langle M\rangle\rangle$ and output the **opposite**. Then run $D$ on $\langle D \rangle$: $D$ accepts $\langle D\rangle$ iff $D$ does not accept $\langle D\rangle$. Contradiction.

Corollary: $\overline{A_{TM}}$ is **not recognizable** (otherwise $A_{TM}$ would be RE and co-RE, hence decidable).

---

## 6. Reductions and Undecidability

### 6.1 Mapping Reductions

$A \le_m B$ if there is a **computable total** function $f$ with
$$w \in A \iff f(w) \in B.$$
"$A$ is no harder than $B$." The function only transforms the *instance*; it never has to solve anything.

| If $A \le_m B$ and... | Then... |
|---|---|
| $B$ decidable | $A$ decidable |
| $B$ recognizable | $A$ recognizable |
| $A$ undecidable | $B$ undecidable |
| $A$ not recognizable | $B$ not recognizable |

Also: $A \le_m B \iff \overline{A} \le_m \overline{B}$, and $\le_m$ is transitive.

> [!warning] The direction trap (most common lost marks)
> To show **$B$ is hard**, reduce a known-hard problem **to** $B$: $A_{TM} \le_m B$.
> Reducing $B$ to $A_{TM}$ proves only that $B$ is recognizable, which tells you nothing about hardness.
> Mnemonic: *the hard thing goes on the left; the arrow points at the thing you are proving hard.*

**Turing reductions** ($A \le_T B$): $A$ is decidable given an oracle for $B$. More flexible (you may call the oracle many times and flip its answer), so $\overline{A_{TM}} \le_T A_{TM}$ holds even though $\overline{A_{TM}} \not\le_m A_{TM}$. Mapping reductions preserve recognizability; Turing reductions only preserve decidability.

### 6.2 Reduction Proof Template

> [!example] Template: prove $B$ undecidable
> 1. **Assume** $R$ decides $B$ (contradiction style), or define a computable $f$ (mapping style).
> 2. **Given** an instance $\langle M, w\rangle$ of $A_{TM}$, **construct** a new machine $M'$ (hard-code $M$ and $w$ into it). $M'$ usually ignores its own input, or uses it in a simple way.
> 3. **Argue both directions:** $M$ accepts $w \Rightarrow \langle M' \rangle \in B$, and $M$ does not accept $w \Rightarrow \langle M'\rangle \notin B$ (or the flipped version).
> 4. **Note** that building $M'$ is computable: you only write down a description, you never run $M$.
> 5. Conclude $R$ would decide $A_{TM}$. Contradiction.

**Worked: $HALT_{TM}$.** Assume $R$ decides $HALT$. Build $S$ on $\langle M, w\rangle$: run $R$; if $M$ does not halt on $w$, reject; otherwise simulate $M$ on $w$ (now guaranteed to halt) and copy its answer. $S$ decides $A_{TM}$. Contradiction.

**Worked: $E_{TM}$.** Given $\langle M, w\rangle$ build $M_1$: "on input $x$: if $x \ne w$ reject; else run $M$ on $w$ and return its answer." Then $L(M_1) = \emptyset \iff M$ does not accept $w$. So $A_{TM} \le_m \overline{E_{TM}}$, giving that $E_{TM}$ is undecidable. Since $\overline{E_{TM}}$ is recognizable (guess a string and run $M$ on it, dovetailed), $E_{TM}$ is **not recognizable**.

**Worked: $EQ_{TM}$.** $E_{TM} \le_m EQ_{TM}$ via $\langle M\rangle \mapsto \langle M, M_\emptyset\rangle$ where $M_\emptyset$ rejects everything. One can also show $A_{TM} \le_m EQ_{TM}$ and $A_{TM} \le_m \overline{EQ_{TM}}$, so $EQ_{TM}$ is **neither RE nor co-RE**.

**Worked: $REGULAR_{TM}$.** Given $\langle M,w\rangle$ build $M_2$: "on $x$: if $x = 0^n1^n$ accept; else run $M$ on $w$ and accept if it accepts." Then $L(M_2) = \Sigma^{*}$ (regular) if $M$ accepts $w$, and $\{0^n1^n\}$ (not regular) otherwise.

### 6.3 Rice's Theorem

> [!important] Rice's Theorem
> Let $P$ be a property of **languages** (so if $L(M_1) = L(M_2)$ then $M_1, M_2$ agree on $P$) that is **nontrivial** (some TM's language has it, some does not). Then $\{\langle M\rangle : L(M) \text{ has } P\}$ is undecidable.

- Instantly kills: "is $L(M)$ empty / finite / regular / context-free / contains $\varepsilon$ / equal to $\Sigma^{*}$?"
- Does **not** apply to properties of the *machine*: "does $M$ have 5 states?", "does $M$ ever move left?", "does $M$ run more than 100 steps on $\varepsilon$?" (the last one is decidable: just simulate 100 steps).
- Does not tell you about recognizability; you still need a reduction for that.

### 6.4 Computation Histories

An **accepting computation history** of $M$ on $w$ is the sequence of configurations $C_1 \# C_2 \# \cdots \# C_\ell$ from start to accept. Checking whether a string is a valid history is *local* (consecutive configs differ only near the head), so weak models can do it:

- **LBA** can check a history directly, giving that $E_{LBA}$ is undecidable.
- A **PDA** can check that a history is *invalid* (guess the spot where two consecutive configs disagree, with every other config written reversed so the stack can compare them). So "does $G$ generate all strings?" asks "are there no valid histories?" giving that $ALL_{CFG}$ is undecidable.

### 6.5 Post Correspondence Problem

Given dominoes $\left[\frac{t_1}{b_1}\right], \dots, \left[\frac{t_k}{b_k}\right]$, is there a sequence $i_1, \dots, i_n$ with $t_{i_1}\cdots t_{i_n} = b_{i_1}\cdots b_{i_n}$? Undecidable (dominoes simulate a computation history, via the intermediate "modified PCP"). PCP is the standard bridge from TMs to **grammar** problems: CFG ambiguity and CFG intersection-emptiness.

### 6.6 Reduction Map

Arrows mean $\le_m$ (or the indicated technique). Everything downstream of $A_{TM}$ is undecidable.

```mermaid
flowchart TD
  DIAG["Diagonalization"] --> ATM["A_TM (RE, undecidable)"]
  ATM -->|"loop instead of reject"| HALT["HALT_TM (RE)"]
  ATM -->|"to complement"| ETM["E_TM (co-RE, not RE)"]
  ETM -->|"compare with M_empty"| EQTM["EQ_TM (neither)"]
  ATM -->|"accept 0^n1^n or everything"| REGTM["REGULAR_TM"]
  ATM -->|"Rice's theorem (general form)"| RICE["Any nontrivial language property"]
  ATM -->|"computation histories"| ELBA["E_LBA"]
  ATM -->|"computation histories (complement)"| ALLCFG["ALL_CFG"]
  ALLCFG -->|"compare with G generating Sigma*"| EQCFG["EQ_CFG"]
  ATM -->|"via MPCP"| PCP["PCP"]
  PCP --> AMB["CFG ambiguity"]
  PCP --> INT["CFG intersection emptiness"]
```

### 6.7 Master Decidability Table

| Problem | DFA/NFA | CFG/PDA | LBA | TM |
|---|---|---|---|---|
| Membership $A$ | D | D | D | RE, not D |
| Emptiness $E$ | D | D | **U** | co-RE, not RE |
| Universality $ALL$ | D | **U** | U | not RE, not co-RE |
| Equivalence $EQ$ | D | **U** | U | not RE, not co-RE |

D = decidable, U = undecidable. The pattern: moving right (to more powerful models), problems become undecidable from the bottom of the column upward. Equivalence and universality go first (at CFGs), then emptiness (at LBAs), then membership (at TMs).

---

## 7. Complexity (If Covered)

Same reduction idea, now with a **polynomial-time** $f$.

- $\mathbf{P}$: decidable in polynomial time by a DTM. $\mathbf{NP}$: polynomial time by an NTM, equivalently **polynomial-time verifiable** given a certificate.
- **NP-complete:** in NP, and every NP problem $\le_p$ it. To prove $B$ NP-complete: (1) $B \in$ NP (give a certificate and poly-time verifier), (2) $A \le_p B$ for a known NP-complete $A$.
- **Cook-Levin:** SAT is NP-complete (encode an NTM tableau as a formula).
- $\mathbf{P} \subseteq \mathbf{NP} \subseteq \mathbf{PSPACE} = \mathbf{NPSPACE}$ (Savitch) $\subseteq \mathbf{EXPTIME}$, and $\mathbf{P} \ne \mathbf{EXPTIME}$ by the time hierarchy theorem.

```mermaid
flowchart TD
  CL["Cook-Levin"] --> SAT
  SAT --> 3SAT["3SAT"]
  3SAT -->|"triangles per clause"| CLQ["CLIQUE"]
  CLQ <-->|"complement graph"| IS["INDEPENDENT-SET"]
  3SAT -->|"variable + clause gadgets"| VC["VERTEX-COVER"]
  IS <-->|"S independent iff V-S is a cover"| VC
  3SAT -->|"zig-zag gadgets"| HP["HAMPATH"]
  HP --> HC["HAMCYCLE"]
  HC --> TSP["TSP decision version"]
  3SAT -->|"digit encoding"| SS["SUBSET-SUM"]
```

---

## 8. Proof Technique Cheat Sheet

| Goal | Technique(s) |
|---|---|
| $L$ is regular | Build a DFA/NFA, write a regex, right-linear grammar, or use closure on known regular languages |
| $L$ is **not** regular | Pumping lemma, Myhill-Nerode (infinitely many distinguishable strings), closure (intersect with a regular language to get a known non-regular one) |
| $L$ is CF | Build a CFG or PDA; closure (union, concat, star, $\cap$ regular) |
| $L$ is **not** CF | CFL pumping lemma, Ogden's lemma (marked positions), closure ($\cap$ regular) |
| $L$ is not a DCFL | Show $\overline{L}$ is not CF |
| $L$ is decidable | Describe a TM that always halts (often: convert to a DFA/CFG and use a known decider) |
| $L$ is RE | Describe a recognizer (simulate, dovetail, guess a certificate) |
| $L$ is undecidable | Reduce from $A_{TM}$ / $HALT$ / $E_{TM}$, or apply Rice |
| $L$ is not RE | Show $\overline{L}$ is RE and $L$ undecidable, or $\overline{A_{TM}} \le_m L$ (equivalently $A_{TM} \le_m \overline{L}$) |
| Minimal DFA has $\ge k$ states | Exhibit $k$ pairwise distinguishable strings |

### 8.1 Pumping Lemma (Regular)

If $L$ is regular, there is a $p$ such that every $s \in L$ with $\lvert s\rvert \ge p$ splits as $s = xyz$ with
1. $xy^iz \in L$ for all $i \ge 0$,
2. $\lvert y\rvert > 0$,
3. $\lvert xy\rvert \le p$.

**Why:** a DFA with $p$ states must repeat a state within the first $p$ symbols; $y$ is the loop.

> [!example] The adversary game for $\{a^nb^n\}$
> Opponent picks $p$. **You** pick $s = a^pb^p$. Opponent picks any split obeying the rules; since $\lvert xy\rvert \le p$, $y = a^k$ with $k \ge 1$. **You** pick $i = 2$: $a^{p+k}b^p \notin L$. Contradiction.
>
> You choose $s$ and $i$; you must handle **every** legal split. Choosing $s$ so that condition 3 pins $y$ down is the whole trick.

### 8.2 Pumping Lemma (Context-Free)

If $L$ is CF, there is a $p$ such that every $s \in L$ with $\lvert s\rvert \ge p$ splits as $s = uvxyz$ with
1. $uv^ixy^iz \in L$ for all $i \ge 0$,
2. $\lvert vy\rvert > 0$,
3. $\lvert vxy\rvert \le p$.

**Why:** a tall enough parse tree repeats a variable on some path; $v$ and $y$ are what the repeated subtree adds on either side.

> [!example] $\{a^nb^nc^n\}$ is not CF
> Take $s = a^pb^pc^p$. Since $\lvert vxy\rvert \le p$, the window $vxy$ touches at most two of the three letter blocks. Pumping with $i=2$ increases at most two of the counts, so they become unequal (or the order breaks if $v$ or $y$ straddles a boundary). Case analysis on where $vxy$ sits is the expected structure of the answer.

> [!warning] Pumping lemma is one-directional
> It is a **necessary** condition only. Satisfying the pumping property does **not** prove a language is regular/CF (there are non-regular languages that pump). Use it only to prove non-membership.

---

## 9. Common Traps

> [!warning] Quick list of classic mistakes
> - A **subset** of a regular language need not be regular ($\{a^nb^n\} \subseteq a^{*}b^{*}$). Same for supersets.
> - Every **finite** language is regular. An infinite union of regular languages need not be.
> - CFLs are **not** closed under intersection or complement, but **are** closed under intersection with a regular language.
> - DCFLs **are** closed under complement but **not** under union.
> - NFA = DFA, NTM = DTM, but NPDA $\ne$ DPDA.
> - "$M$ halts on $w$" is not decidable just because "simulate $M$ on $w$" is a well-defined process; simulation may never end.
> - Recognizable languages are not closed under complement; to union two recognizers, run them **in parallel** (alternate steps), not sequentially.
> - Rice's theorem is about $L(M)$, not about $M$'s structure or running time.
> - In reductions, the constructed machine $M'$ is only *described*, never run, by the reduction itself; that is why $f$ is computable even though $M$ may loop.
> - In NFA to DFA, the empty set $\emptyset$ is a legitimate (dead) state; include it if it is reachable.