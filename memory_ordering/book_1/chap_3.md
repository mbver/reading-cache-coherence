This chapter delves into memory consistency models (a.k.a. memory models) that define the
behavior of shared memory systems for programmers and implementors. These models define
correctness so that programmers know what to expect and implementors know what to provide.
We first motivate the need to define memory behavior (Section 3.1), say what a memory consistency
model should do (Section 3.2), and compare and contrast consistency and coherence
(Section 3.3).
We then explore the (relatively) intuitive model of sequential consistency (SC). SC is
important because it is what many programmers expect of shared memory and provides a foundation
for understanding the more relaxed (weak) memory consistency models presented in the
next two chapters. We first present the basic idea of SC (Section 3.4) and present a formalism of
it that we will also use in subsequent chapters (Section 3.5). We then discuss implementations
of SC, starting with naive implementations that serve as operational models (Section 3.6), a
basic implementation of SC with cache coherence (Section 3.7), more optimized implementations
of SC with cache coherence (Section 3.8), and the implementation of atomic operations
(Section 3.9). We conclude our discussion of SC by providing a MIPS R10000 case study (Section
3.10) and pointing to some further reading (Section 3.11).

```txt
  programmers -> what to expect -> correctness
  implementors -> what to provide

  sequential consistency -> foundation -> relaxed (weak) consistency
    -> formalism -> naive implementation -> basic implementation (cache coherence) -> optimized implementation (cache coherence) -> atomic operations
```

PROBLEMS WITH SHARED MEMORY BEHAVIOR
To see why shared memory behavior must be defined, consider the example execution of two
cores1 depicted in Table 3.1. (This example, as is the case for all examples in this chapter, assumes
that the initial values of all variables are zero.) Most programmers would expect that core C2’s
register r2 should get the value NEW. Nevertheless, r2 can be 0 in some of today’s computer
systems.
Hardware can make r2 get the value 0 by reordering core C1’s stores S1 and S2. Locally
(i.e., if we look only at C1’s execution and do not consider interactions with other threads), this
reordering seems correct because S1 and S2 access different addresses. The sidebar on page 18
describes a few of the ways in which hardware might reorder memory accesses, including these
stores. Readers who are not hardware experts may wish to trust that such reordering can happen
(e.g., with a write buffer that is not first-in–first-out).

```txt
reordering stores -> different addresses -> seem correct -> write buffer not FIFO

```

This sidebar describes a few of the ways in which modern cores may reorder memory
accesses to different addresses. Those unfamiliar with these hardware concepts may wish to
skip this on first reading. Modern cores may reorder many memory accesses, but it suffices
to reason about reordering two memory operations. In most cases, we need to reason only
about a core reordering two memory operations to two different addresses, as the sequential
execution (i.e., von Neumann) model generally requires that operations to the same address
execute in the original program order. We break the possible reorderings down into three
cases based on whether the reordered memory operations are loads or stores.

```txt
reordering -> two different addresses -> sequential execution -> requires same address in program order
```

Store-store reordering. Two stores may be reordered if a core has a non-FIFO write
buffer that lets stores depart in a different order than the order in which they entered. This
might occur if the first store misses in the cache while the second hits or if the second store
can coalesce with an earlier store (i.e., before the first store). Note that these reorderings
are possible even if the core executes all instructions in program order. Reordering stores to
different memory addresses has no effect on a single-threaded execution. However, in the
multithreaded example of Table 3.1, reordering Core C1’s stores allows Core C2 to see flag
as SET before it sees the store to data. Note that the problem is not fixed even if the write
buffer drains into a perfectly coherent memory hierarchy. Coherence will make all caches
invisible, but the stores are already reordered.

```txt
  store-store reordering -> non-FIFO write buffer -> cache miss/coalesce -> multithreaded -> observe differently
```

Load-load reordering. Modern dynamically scheduled cores may execute instructions
out of program order. In the example of Table 3.1, Core C2 could execute loads L1
and L2 out of order. Considering only a single-threaded execution, this reordering seems
safe because L1 and L2 are to different addresses. However, reordering Core C2’s loads
behaves the same as reordering Core C1’s stores; if the memory references execute in the
order L2, S1, S2, and L1, then r2 is assigned 0. This scenario is even more plausible if the
branch statement B1 is elided, so no control dependence separates L1 and L2.

```txt
  branch is elided -> L2 happens first -> S1, S2 -> L1 happens -> L2 already holds stale data
  weak load-load ordering -> reordering for load-load occurs -> need barrier
```

Load-store and store-load reordering. Out-of-order cores may also reorder loads
and stores (to different addresses) from the same thread. Reordering an earlier load with
a later store (a load-store reordering) can cause many incorrect behaviors, such as loading
a value after releasing the lock that protects it (if the store is the unlock operation). The
example in Table 3.3 illustrates the effect of reordering an earlier store with a later load (a
store-load reordering). Reordering Core C1’s accesses S1 and L1 and Core C2’s accesses
S2 and L2 allows the counterintuitive result that both r1 and r2 are 0. Note that store-load
reorderings may also arise due to local bypassing in the commonly implemented FIFO write
buffer, even with a core that executes all instructions in program order.
A reader might assume that hardware should not permit some or all of these behaviors,
but without a better understanding of what behaviors are allowed, it is hard to
determine a list of what hardware can and cannot do.

```txt
- load-store re-ordering: lock example -> L: read value -> S: store unlock
  -> if S is visible before L, other core can acquire lock while core 1 is reading value
- store-load re-ordering: core 1: S: x = 1, L: r1 = y -> core 2: S: y = 1, L: r1=x -> re-ordering: core 1: y = 0, core 2: x = 0
- x86 TSO: allows store-load reordering, weaker models (ARM, RISC-V) needs barriers and acquire/release
```

Some readers might object to this example because it is non-deterministic (multiple outcomes
are allowed) and may be a confusing programming idiom. However, in the first place, all
current multiprocessors are non-deterministic by default; all architectures of which we are aware
permit multiple possible interleavings of the executions of concurrent threads. The illusion of determinism
is sometimes, but not always, created by software with appropriate synchronization
idioms. Thus, we must consider non-determinism when defining shared memory behavior.
Furthermore, memory behavior is usually defined for all executions of all programs, even
those that are incorrect or intentionally subtle (e.g., for non-blocking synchronization algorithms).
In Chapter 5, however, we will see some high-level language models that allow some
executions to have undefined behavior, e.g., executions of programs with data races.

```txt
  - non-deterministic -> permit multiple possible interleavings -> shared memory behavior
  - determinism -> illusion -> software -> synchronization idioms
```

WHAT IS A MEMORY CONSISTENCY MODEL?
The examples in the previous sub-section illustrate that shared memory behavior is subtle, giving
value to precisely defining (a) what behaviors programmers can expect and (b) what optimizations
system implementors may use. A memory consistency model disambiguates these issues.
A memory consistency model, or, more simply, a memory model, is a specification of the allowed
behavior of multithreaded programs executing with shared memory. For a multithreaded
program executing with specific input data, it specifies what values dynamic loads may return.
Unlike a single-threaded execution, multiple correct behaviors are usually allowed.
In general, a memory consistency model MC gives rules that partition executions into
those obeying MC (MC executions) and those disobeying MC (non-MC executions). This partitioning
of executions, in turn, partitions implementations. An MC implementation is a system
that permits only MC executions, while a non-MC implementation sometimes permits non-MC
executions.

```txt
  - what behaviors programmers can expect
  - what optimizations the implementors may use
  - multithreaded -> dynamic loads -> multiple correct behaviors
  - a model splits 2 types of executions: MC and non-MC (MC = memory consistent)
  - every architecture -> a MC model it obeys -> relax rules of SC
    - higher performance: out-of-order, speculative execution, non-blocking caches -> hides latency
    - write buffering, store to load forwarding
    - lower energy/area: avoid heavy global ordering
  - hardware -> specify model -> weaker
    - -> fences/barriers, atomic consistent ops (acquire/release/sequentially consistent)
      - -> restrict reordering at synchronization point

```

Finally, we have been vague regarding the level of programming. We begin by assuming
that programs are executables in a hardware instruction set architecture, and we assume that
memory accesses are to memory locations identified by physical addresses (i.e., we are not considering
the impact of virtual memory and address translation). In Chapter 5, we will discuss
issues with high-level languages (HLLs). We will see then, for example, that a compiler allocating
a variable to a register can affect an HLL memory model in a manner similar to hardware
reordering memory references

```txt
  program -> executables -> ISA -> memory access -> physical addresses
    -> high-level language -> compiler -> variable -> register ->memory model
      - register allocation -> can hide write to an address
      - compiler reordering, dead load/store elimination
      * has to handle both: compiler optimizations and hardware memory reordering
```

It may seem that cache coherence defines shared memory behavior. It does not. As we
can see from Figure 3.1, the coherence protocol simply provides the processor core pipeline
an abstraction of a memory system. It alone cannot determine shared memory behavior; the pipeline matters, too.
If, for example, the pipeline reorders and presents memory operations to
the coherence protocol in an order contrary to program order—even if the coherence protocol
does its job correctly—shared memory correctness may not ensue.
In summary:
• Cache coherence does not equal memory consistency.
• A memory consistency implementation can use cache coherence as a useful “black box.”

```txt
cache coherence -> abstraction of memory system -> black box -> core pipeline -> program
pipeline -> affects consistency -> obey program order
```

Arguably the most intuitive memory consistency model is SC. It was first formalized by Lamport
[12], who called a single processor (core) sequential if “the result of an execution is the same
as if the operations had been executed in the order specified by the program.” He then called
a multiprocessor sequentially consistent if “the result of any execution is the same as if the operations
of all processors (cores) were executed in some sequential order, and the operations of
each individual processor (core) appear in this sequence in the order specified by its program.”
This total order of operations is called memory order. In SC, memory order respects each core’s
program order, but other consistency models may permit memory orders that do not always
respect the program orders.

```txt
- result of execution = values of every dynamic load
- sequential consistency -> single core -> re-ordering, bypassing -> same result as program order
  -> multiple cores -> interleaving -> global sequential order -> respect program order
  -> loose, messy definition, slow on hardware
  -> useful -> mental model -> reasoning -> design algorithms -> fences/atomics
            -> baseline for weaker models -> see where SC constraint drops
            -> exposes exact cost of hardware optimization
```

Figure 3.2 depicts an execution of the example program from Table 3.1. The middle vertical
downward arrow represents the memory order (<m) while each core’s downward arrow
represents its program order (<p). We denote memory order using the operator <m, so op1 <m op2 implies that op1 precedes op2 in memory order. Similarly, we use the operator <p to denote
program order for a given core, so op1 <p op2 implies that op1 precedes op2 in that core’s
program order. Under SC, memory order respects each core’s program order. “Respects” means
that op1 <p op2 implies op1 <m op2. The values in comments (/* ... */) give the value loaded
or stored. This execution terminates with r2 being NEW. More generally, all executions of Table
3.1’s program terminate with r2 as NEW. The only non-determinism—how many times L1
loads flag as 0 before it loads the value SET once—is unimportant.

```txt
  - <m: precedes in memory order: op1 <m op2: op1 is before op2 in memory order
  - <p: prededs in program order: op1 <p op2: op1 is before op2 in program order
  - SC: global memory order respects program order: op1 <m op2 => op1 <p op2
```

In this section, we define SC more precisely, especially to allow us to compare SC with the
weaker consistency models in the next two chapters. We adopt the formalism of Weaver and
Germond [20]—an axiomatic method to specify consistency which we discuss more in Chapter
11—with the following notation: L(a) and S(a) represent a load and a store, respectively, to
address a. Orders <p and <m define program and global memory order, respectively. Program
order <p is a per-core total order that captures the order in which each core logically (sequentially)
executes memory operations. Global memory order <m is a total order on the memory
operations of all cores.

```txt
L(a), S(a): load and store of a
<p: program order, <m: memory order
```

An SC execution requires the following.
(1) All cores insert their loads and stores into the order <m respecting their program order,
regardless of whether they are to the same or different addresses (i.e., a=b or a ¤ b). There
are four cases:

```txt
  program order -> interleaving -> memory order
```

```txt
• If L(a) <p L(b) => L(a) <m L(b) /* Load!Load _/
• If L(a) <p S(b) => L(a) <m S(b) /_ Load!Store _/
• If S(a) <p S(b) => S(a) <m S(b) /_ Store!Store _/
• If S(a) <p L(b) => S(a) <m L(b) /_ Store!Load */
```

(2) Every load gets its value from the last store before it (in global memory order) to the same
address:
Value of L(a) = Value of MAX <m {S(a) | S(a) <m L(a)}, where MAX <m denotes “latest
in memory order.”

```txt
  load -> value -> from last store
```

Atomic read-modify-write (RMW) instructions, which we discuss in more depth in Section
3.9, further constrain allowed executions. Each execution of a test-and-set instruction, for
example, requires that the load for the test and the store for the set logically appear consecutively
in the memory order (i.e., no other memory operations for the same or different addresses
interpose between them).

```txt
  - atomic read-modify-write -> more constraint -> load and store -> consecutive in memory order
    - > no other memory op for ANY address between them
    - > that breaks ATOMIC semantics
```

An SC implementation permits only SC executions. Strictly speaking, this is the safety
property for SC implementations (do no harm). SC implementations should also have some
liveness properties (do some good). Specifically, a store must become eventually visible to a load
that is repeatedly attempting to load that location. This property, referred to as eventual writepropagation,
is typically ensured by the coherence protocol. More generally, starvation avoidance
and some fairness are also valuable, but these issues are beyond the scope of this discussion.

```txt
SC implementation -> liveness -> store -> eventually visible to a load -> repeatedly attempting -> eventual write propagation
  -> starvation avoidance, fairness -> beyond
```

The Multitasking Uniprocessor
First, one can implement SC for multithreaded user-level software by executing all threads on
a single sequential core (a uniprocessor). Thread T1’s instructions execute on core C1 until a
context switch to thread T2, etc. On a context switch, any pending memory operations must be
completed before switching to the new thread. Because each thread’s instructions in its quanta
execute as one atomic block (and because the uniprocessor correctly honors memory dependencies),
all of the SC rules are enforced

```txt
multithreaded -> single processor -> context switch -> instructions -> quanta -> atomic block -> SC applied
```

The Switch
Second, one can implement SC with a set of cores C, a single switch, and memory, as depicted
in Figure 3.4. Assume that each core presents memory operations to the switch one at a time
in its program order. Each core can use any optimizations that do not affect the order in which
it presents memory operations to the switch. For example, a simple five-stage in-order pipeline
with branch prediction can be used.
Assume next that the switch picks one core, allows memory to fully satisfy the load or store,
and repeats this process as long as requests exist. The switch may pick cores by any method (e.g.,
random) that does not starve a core with a ready request. This implementation operationally
implements SC by construction.

```txt
  cores -> switch -> memory
    -> optimizations: pipeline + branch predictions -> not affecting program order -> ok
```

Assessment
The good news from these implementations is that they provide operational models defining
(1) allowed SC executions and (2) SC implementation “gold standards.” (In Chapter 11, we will
see that such operational models can be used to formally specify consistency models.) The switch
implementation also serves as an existence proof that SC can be implemented without caches
or coherence.
The bad news, of course, is that the performance of these implementations does not scale
up with increasing core count, due to the sequential bottleneck of using a single core in the first
case and the single switch/memory in the second case. These bottlenecks have led some people
to incorrectly conclude that SC precludes true parallel execution. It does not, as we will see next.

```txt
  switch -> good -> SC -> standards -> operational model -> formalizing -> proof
    -> bad -> performance -> not scale with core count -> bottlenecks
```

A BASIC SC IMPLEMENTATION WITH CACHE COHERENCE
Cache coherence facilitates SC implementations that can execute non-conflicting loads and
stores—two operations conflict if they are to the same address and at least one of them is a
store—completely in parallel. Moreover, creating such a system is conceptually simple.

```txt
  conflicting ops -> same address -> at least 1 store -> at the same time
```

Here, we treat coherence as mostly a black box that implements the SWMR invariant
of Chapter 2. We provide some implementation intuition by opening the coherence block box
slightly to reveal simple level-one (L1) caches that:
• use state modified (M) to denote an L1 block that one core can write and read,
• use state shared (S) to denote an L1 block that one or more cores can only read, and
• have GetM and GetS denote coherence requests to obtain a block in M and S, respectively.
We do not require a deep understanding of how coherence is implemented, as discussed
in Chapter 6 and beyond.

```txt
coherence -> blackbox -> SWMR invariant
L1 caches -> states:
  - M: can write and read
  - S: can read only
  - GetM, GetS -> requests -> block in M or S
```

Figure 3.5a depicts the model of Figure 3.4 with the switch and memory replaced by a
cache-coherent memory system represented as a black box. Each core presents memory operations
to the cache-coherent memory system one at a time in its program order. The memory
system fully satisfies each request before beginning the next request for the same core.

```txt
switch and memory -> cache-coherent memory -> core -> memory ops -> 1 at a time -> program order -> complete a request for 1 core -> before next request for the same core
```

Figure 3.5b “opens” the memory system black box a little to reveal that each core connects
to its own L1 cache (we will talk about multithreading later). The memory system can respond
to a load or store to block B if it has B with appropriate coherence permissions (state M or S for
loads and M for stores). Moreover, the memory system can respond to requests from different
cores in parallel, provided that the corresponding L1 caches have the appropriate permissions.
For example, Figure 3.6a depicts the cache states before four cores each seek to do a memory
operation. The four operations do not conflict, can be satisfied by their respective L1 caches,
and therefore can be done concurrently. As depicted in Figure 3.6b, we can arbitrarily order
these operations to obtain a legal SC execution model. More generally, operations that can be
satisfied by L1 caches always can be done concurrently because coherence’s SWMR invariant
ensures they are non-conflicting.

```txt
core -> L1 -> states: M for stores, S for loads -> respond in parallel -> not conflict -> order -> SC
```

Assessment
We have created an implementation of SC that:
• fully exploits the latency and bandwidth benefits of caches,
• is as scalable as the cache coherence protocol it uses, and
• decouples the complexities of implementing cores from implementing coherence

```txt
exploit -> cache -> latency, bandwidth -> scalable -> coherence protocols -> decopules cores and coherence
```

3.8 OPTIMIZED SC IMPLEMENTATIONS WITH CACHE COHERENCE
Most real core implementations are more complicated than our basic SC implementation with
cache coherence. Cores employ features like prefetching, speculative execution, and multithreading
in order to improve performance and tolerate memory access latencies. These features interact
with the memory interface, and we now discuss how these features impact the implementation
of SC. It is worth bearing in mind that any feature or optimization is legal as long as it does not
produce an end result (values returned by loads) that violates SC.

```txt
real core -> features -> prefetching, speculative execution, multithreading -> performance, tolerate memory access latencies
        -> interact with memory interface -> not violates SC
```

Non-Binding Prefetching
A non-binding prefetch for block B is a request to the coherent memory system to change B’s
coherence state in one or more caches. Most commonly, prefetches are requested by software,
core hardware, or the cache hardware to change B’s state in the level-one cache to permit loads
(e.g., B’s state is M or S) or loads and stores (B’s state is M) by issuing coherence requests such
as GetS and GetM. Importantly, in no case does a non-binding prefetch change the state of a
register or data in block B. The effect of the non-binding prefetch is limited to within the “cachecoherent
memory system” block of Figure 3.5a, making the effect of non-binding prefetches
on the memory consistency model to be the functional equivalent of a no-op. So long as the
loads and stores are performed in program order, it does not matter in what order coherence
permissions are obtained.
Implementations may do non-binding prefetches without affecting the memory consistency
model. This is useful for both internal cache prefetching (e.g., stream buffers) and more
aggressive cores.

```txt
  software/core -> cache L1 -> change block B state -> permit loads (GetS) or stores(GetM) -> no change in register/data
```

Speculative Cores
Consider a core that executes instructions in program order, but also does branch prediction
wherein subsequent instructions, including loads and stores, begin execution, but may be
squashed (i.e., have their effects nullified) on a branch misprediction. These squashed loads and
stores can be made to look like non-binding prefetches, enabling this speculation to be correct
because it has no effect on SC. A load after a branch prediction can be presented to the L1
cache, wherein it either misses (causing a non-binding GetS prefetch) or hits and then returns
a value to a register. If the load is squashed, the core discards the register update, erasing any
functional effect from the load—as if it never happened. The cache does not undo non-binding
prefetches, as doing so is not necessary and prefetching the block can help performance if the
load gets re-executed. For stores, the core may issue a non-binding GetM prefetch early, but it
does not present the store to the cache until the store is guaranteed to commit.

```txt
  branch prediction -> prefetch subsequent instructions -> loads and stores
    -> misprediction -> load -> non-binding GetS -> discard register update
                    -> store -> non-binding GetM -> not present to cache
```

Dynamically Scheduled Cores
Many modern cores dynamically schedule instruction execution out of program order to achieve
greater performance than statically scheduled cores that must execute instructions in strict program
order. A single-core processor that uses dynamic or out-of-(program-)order scheduling
must simply enforce true data dependences within the program. However, in the context of a
multicore processor, dynamic scheduling introduces a new issue: memory consistency speculation.
Consider a core that wishes to dynamically reorder the execution of two loads, L1 and
L2 (e.g., because L2’s address is computed before L1’s address). Many cores will speculatively
execute L2 before L1, and they are predicting that this reordering is not visible to other cores,
which would violate SC.

```txt
dynamically scheduled cores -> out of program order -> performance
  multicore -> memory consistency -> reordering 2 loads L1 and L2 -> another core observe -> violate SC
  (another core might do S2 and current core does L2 before L1, then using L2 as flag will fail)
```

Speculating on SC requires that the core verify that the prediction is correct. Gharachorloo
et al. [8] presented two techniques for performing this check. First, after the core speculatively executes L2, but before it commits L2, the core could check that the speculatively accessed
block has not left the cache. So long as the block remains in the cache, its value could not have
changed between the load’s execution and its commit. To perform this check, the core tracks
the address loaded by L2 and compares it to blocks evicted and to incoming coherence requests.
An incoming GetM indicates that another core could observe L2 out of order, and this GetM
would imply a mis-speculation and squash the speculative execution.

```txt
  L2 is prefetched -> check if it changes before commit -> coherence machinery tracks speculative load -> incoming getM for L2 address -> invalidated -> evict L2 address? -> invalidated
```

The second checking technique is to replay each speculative load when the core is ready to
commit the load2 [2, 17]. If the value loaded at commit does not equal the value that was previously
loaded speculatively, then the prediction was incorrect. In the example, if the replayed load
value of L2 is not the same as the originally loaded value of L2, then the load-load reordering has
resulted in an observably different execution and the speculative execution must be squashed.

```txt
  - replay: at commit time, do L2 again. if it is not evicted, it will be in L1, so that is fast. if is not change, it will be the same as prefetched value. if it is different, squash, load it again
```

Non-Binding Prefetching in Dynamically Scheduled Cores
A dynamically scheduled core is likely to encounter load and store misses out of program order.
For example, assume that program order is Load A, Store B, then Store C. The core may initiate
non-binding prefetches “out of order,” e.g., GetM C first and then GetS A and GetM B in
parallel. SC is not affected by the order of non-binding prefetches. SC requires only that a core’s
loads and stores (appear to) access its level-one cache in program order. Coherence requires the
level-one cache blocks to be in the appropriate states to receive loads and stores.
Importantly, SC (or any other memory consistency model):
• dictates the order in which loads and stores (appear to) get applied to coherent memory
but
• does NOT dictate the order of coherence activity.

```txt
  - Load A, Store B, Store C -> GetM C, GetS A, GetM B -> nonbinding prefeteches not affect SC
  - coherence activity not affect SC
  - only access to L1-cache in program order needed
```

Multithreading
Multithreading—at coarse grain, fine grain, or simultaneous—can be accommodated by SC implementations.
Each multithreaded core should be made logically equivalent to multiple (virtual)
cores sharing each level-one cache via a switch where the cache chooses which virtual core to
service next. Moreover, each cache can actually serve multiple non-conflicting requests concurrently
because it can pretend that they were serviced in some order. One challenge is ensuring
that a thread T1 cannot read a value written by another thread T2 on the same core before the
store has been made “visible” to threads on other cores. Thus, while thread T1 may read the
value as soon as thread T2 inserts the store in the memory order (e.g., by writing it to a cache
block in state M), it cannot read the value from a shared load-store queue in the processor core.

```txt
multithreading -> switch -> L1-cache -> choose core -> serve concurrent non-conflicting requests
  -> write -> no read by other -> before visible -> state M
```

Sidebar: Advanced SC Optimizations
This sidebar describes some advanced SC optimizations.
Post-retirement speculation. A single-core processor typically employs a structure
called the write (store) buffer for hiding the latency of store misses; a store retires from the
processor pipeline into the write buffer from where it drains into the cache/memory system
off the critical path. This is safe on a single-core as long as loads check the write buffer for
outstanding stores to the same address. On a multicore, however, the SC ordering rules
preclude the naive use of a write buffer. Dynamically scheduled cores can hide some, but
not all, of the store miss latency. To hide even more of the store miss latency, there have
been many proposals for aggressive implementations of SC, utilizing speculation beyond
the instruction window. The key idea is to speculatively retire loads and stores past pending
store misses, while maintaining the state of speculatively retired instructions separately at
either a fine granularity [9, 16] or coarse-grained chunks [1, 3, 11, 19].

```txt
S1 is cache missed -> must wait 80 cycles -> L2 and S3 are fetched out of order -> into Reorder Buffer (ROB)
- L2 and S3 eventually resolved -> results -> stored in another speculative buffer (checkpoint)
- when L1 finished, it will check for any SC violation
  -> no violations -> commit
  -> violated -> squash (rollback) and replay
```

Non-speculative reordering. It is even possible to non-speculatively perform memory
operations out of order while enforcing SC, as long as the reordering is invisible to other
cores [7, 18]. How do you ensure that reordering is invisible to other cores, without rollback
recovery?
One approach (dubbed coherence delaying) involves delaying coherence requests:
specifically, when a younger memory operation is retired past a pending older one, coherence
requests to the younger one’s location are delayed until the older memory operation
retires. There is an inherent deadlock hazard with coherence delaying that necessitates careful
deadlock avoidance mechanisms. In the example shown in Table 3.3, if both loads L1
and L2 retire past the stores and coherence requests to the respective locations are delayed,
this can prevent either of the stores from completing, thereby leading to a deadlock.

```txt
- example: core0: data = 1, ready = 1. core 1: if ready load data. in core 2, if S2 set ready before S1 set data
  - S2 is retired but its coherence request is delayed
  - delayed request is stored in a buffer
  - when S1 retired and its coherence request is out, coherence request for S2 is released
```

Another approach (dubbed predecessor serialization) requires the older memory operation
to do just enough—typically serializing at a central point—to ensure that it is safe for
younger operations to complete past it. Conflict ordering [6] allows for loads and stores to
retire past a pending store miss, as soon as the pending store serializes at the directory and
determines a global list of pending stores; as long as the younger memory operation does not
conflict with this list, it can safely retire. Gope and Lipasti [4] propose an approach tailored
for in-order processors, wherein every load or store obtains a mutex from the directory in
program order, but can retire out of order.

```txt
- core 1: S1: data = 1, S2: ready = 1
- core 2: L1: r0 = ready, if r0 = 1 L2: r1 = data
- directory serialization: S1 (pending) -> S2 (not conflict with S1 -> can retire early)
  -> L1 (not conflict with S1) -> resolve -> L2: CONFLICT with S1 -> wait until S1 resolves
```

Finally, it is possible to leverage the help of the compiler or the memory management
unit to determine accesses that can be safely reordered [5]. For example, two accesses to
thread-private or read-only variables can be safely reordered.

```txt
  safely reordered -> thread-private or read-only variables
```

ATOMIC OPERATIONS WITH SC
To write multithreaded code, a programmer needs to be able to synchronize the threads, and
such synchronization often involves atomically performing pairs of operations. This functionality
is provided by instructions that atomically perform a “read-modify-write” (RMW), such as
the well-known “test-and-set,” “fetch-and-increment,” and “compare-and-swap.” These atomic
instructions are critical for proper synchronization and are used to implement spin-locks and
other synchronization primitives. For a spin-lock, a programmer might use an RMW to atomically
read whether the lock’s value is unlocked (e.g., equal to 0) and write the locked value (e.g.,
equal to 1). For the RMW to be atomic, the read (load) and write (store) operations of the
RMW must appear consecutively in the total order of operations required by SC.

```txt
  - multithreaded -> atomic pairs of ops -> read-modify-write -> test-and-set, fetch-and-increment, compare-and-swap
  - spin-locks -> RMW -> read lock's value -> check if it is 0 -> write lock value -> 1
  - RMW -> atomic -> load + store -> consecutive -> SC
```

Implementing atomic instructions in the microarchitecture is conceptually straightforward,
but naive designs can lead to poor performance for atomic instructions. A correct but
simplistic approach to implementing atomic instructions would be for the core to effectively
lock the memory system (i.e., prevent other cores from issuing memory accesses) and perform
its read, modify, and write operations to memory. This implementation, although correct and
intuitive, sacrifices performance.

```txt
naive design -> lock memory system -> read/write/modify -> poor performance
```

More aggressive implementations of RMWs leverage the insight that SC requires only
the appearance of a total order of all requests. Thus, an atomic RMW can be implemented by
first having a core obtain the block in state M in its cache, if the block is not already there in that
state. The core then needs to only load and store the block in its cache—without any coherence
messages or bus locking—as long as it waits to service any incoming coherence request for the
block until after the store. This waiting does not risk deadlock because the store is guaranteed
to complete.

```txt
aggressive -> Sc -> total order of all requests -> obtain block state M -> load and store -> in cache -> no coherence message or bus locking -> service other requests for the block after store -> no deadlock

=> only cache block in state M is enough
```

An even more optimized implementation of RMWs could allow more time between when
the load part and store part perform, without violating atomicity. Consider the case where the
block is in a read-only state in the cache. The load part of the RMW can speculatively perform
immediately, while the cache controller issues a coherence request to upgrade the block’s state
to read-write. When the block is then obtained in read-write state, the write part of the RMW
performs. As long as the core can maintain the illusion of atomicity, this implementation is correct.
To check whether the illusion of atomicity is maintained, the core must check whether the
loaded block is evicted from the cache between the load part and the store part; this speculation
support is the same as that needed for detecting mis-speculation in SC (Section 3.8).

```txt
speculation -> load first -> coherence request -> upgrade block to read-write -> check if block is evicted or modified in between -> detect mis-speculation
- have a buffer to track speculation of X -> for messages or eviction, invalidate it -> when getM arrives, returns invalidation
```
