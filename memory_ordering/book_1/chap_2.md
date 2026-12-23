In this primer, we consider systems with multiple processor cores that share memory. That is, all
cores can perform loads and stores to all (physical) addresses. The baseline system model includes
a single multicore processor chip and off-chip main memory, as illustrated in Figure 2.1. The
multicore processor chip consists of multiple single-threaded cores, each of which has its own
private data cache, and a last-level cache (LLC) that is shared by all cores. Throughout this
primer, when we use the term “cache,” we are referring to a core’s private data cache and not
the LLC. Each core’s data cache is accessed with physical addresses and is write-back. The cores
and the LLC communicate with each other over an interconnection network. The LLC, despite
being on the processor chip, is logically a “memory-side cache” and thus does not introduce
another level of coherence issues. The LLC is logically just in front of the memory and serves to
reduce the average latency of memory accesses and increase the memory’s effective bandwidth.
The LLC also serves as an on-chip memory controller.

```txt
core -> private cache
  -> cache controller -> interconnect -> LLC/Memory Controller -> Last-Level Cache
                                                          |----> Memory

cache = private cache

```

```md
**Write-back** (also called **copy-back**) is a cache write policy where a store (write) updates **only the local cache line** at first and marks that line as **dirty** (modified)—without immediately writing the new value down to main memory or the next lower cache level.

The updated data is written back to main memory (or lower-level memory) **later**, typically when:

- That cache line is **evicted** (replaced) to make room for another block, or
- Another core/agent requests the block and the local cache must flush/supply the updated data (for instance, in a cache-coherent system).

### Why It Matters in a Coherent Cache

1. **Fewer memory writes:** Repeated writes to the same cache block stay in the fast local cache instead of generating traffic to main memory on every store.
2. **Ownership & dirty state:** Because main memory can hold stale data while a cache line is dirty, the cache must track modified (`M`) state and step in to supply or write back the latest value when another core needs that address.

### Write-Back vs. Write-Through (Quick Contrast)

- **Write-back:** Updates the cache line now (marks it dirty) and writes to lower memory **later** on eviction or coherence demand. Faster for repeated writes, slightly more complex state/eviction logic.
- **Write-through:** Updates the cache line **and** writes through to lower memory right away on every store. Simpler memory state, but creates more write traffic to lower memory.
```

The processor cores interact with the coherence protocol through a coherence interface
(Figure 2.2) that provides two methods: (1) a read-request method that takes in a memory location
as the parameter and returns a value; and (2) a write-request method that takes in a memory
location and a value (to be written) as parameters and returns an acknowledgment.

```txt
coherence interface -> read-request(location) -> value
                    -> write-request(location, value) -> ack
```

There are many coherence protocols that have appeared in the literature and been employed
in real processors. We classify these protocols into two categories based on the nature of
their coherence interfaces—specifically, based on whether there is a clean separation of coherence
from the consistency model or whether they are indivisible.
Consistency-agnostic coherence. In the first category, a write is made visible to all other cores
before returning. Because writes are propagated synchronously, the first category presents an
interface that is identical to that of an atomic memory system (with no caches). Thus, any subsystem
that interacts with the coherence protocol—e.g., the processor core pipeline—can assume
it is interacting with an atomic memory system with no caches present. From a consistency
enforcement perspective, this coherence interface enables a nice separation of concerns.
The cache coherence protocol abstracts away the caches completely and presents an illusion of
atomic memory—it is as if the caches are removed and only the memory is contained within the
coherence box (Figure 2.2)—while the processor core pipeline enforces the orderings mandated
by the consistency model specification.

Consistency-directed coherence. In the second, more-recent category, writes are propagated
asynchronously—a write can thus return before it has been made visible to all processors, thus
allowing for stale values (in real time) to be observed. However, in order to correctly enforce
consistency, coherence protocols in this class must ensure that the order in which writes are
eventually made visible adheres to the ordering rules mandated by the consistency model. Referring
back to Figure 2.2, both the pipeline and the coherence protocol enforce the orderings
mandated by the consistency model. This second category emerged to support throughput-based
general-purpose graphics processing units (GP-GPUs) and gained prominence after the publication
of the first edition of this primer.1
The primer (and the rest of the chapter) focuses on the first class of coherence protocols.
We discuss the second class of coherence protocols in the context of heterogeneous coherence
(Chapter 10).

```txt
2 types of coherence protocols
  - consistency-agnostic -> write -> visible to all cores before returning -> synchronous propagation -> atomic memory system -> no cache -> pipeline assumes no cache -> separation of concerns
  - coherence-directed -> asynchronous write -> return before visible to all cores -> stale values -> eventually visible -> ordering rules -> consistency model -> both pipeline and coherence protocol enforce consistency -> support GPUs
```

```md
**More than one instruction is running at once**—that is the whole point of a pipeline.

Instead of finishing Instruction 1 completely before starting Instruction 2, the core splits work into stages (like **Fetch**, **Decode**, **Execute**, **Memory**, **Commit**) and overlaps different instructions in different stages at the same time.

### How Multiple Instructions Run Together

Think of a 5-stage pipeline running instructions `I1`, `I2`, `I3`:

- **Cycle 1:** `I1` is in **Fetch**.
- **Cycle 2:** `I1` moves to **Decode**; `I2` enters **Fetch**.
- **Cycle 3:** `I1` moves to **Execute**; `I2` is in **Decode**; `I3` enters **Fetch**.

At Cycle 3, **three instructions are actively moving through the pipeline** in the same clock cycle, each at a different stage.

### Two Key Nuances for Assembly Order

1. **In-order vs. out-of-order execution:**

- An **in-order pipeline** fetches, issues, and executes instructions in program order, stalling later instructions if an earlier one is blocked (for example, waiting on a cache miss).
- An **out-of-order (OoO) pipeline** still fetches/decodes in program order, but can execute later independent instructions early while an earlier slow instruction (like a load miss) waits—then **commits** (finalizes architectural state) back in **program order**.

2. **Hazards and stalls:** Even when instructions overlap, they cannot always advance every cycle. If `I2` needs a result `I1` has not produced yet (**data hazard**), or a branch was mispredicted (**control hazard**), stages stall or flush speculative work.

### Why This Connects Back to Coherence & Consistency

Because multiple instructions (including multiple loads and stores) can be in flight at once in the pipeline, a load or store might reach its memory stage or launch a coherence request early—while the core still tracks which instructions are speculative and enforces **program-order commit** when the memory consistency model requires it.
```

(CONSISTENCY-AGNOSTIC) COHERENCE
INVARIANTS
What invariants must a coherence protocol satisfy to make the caches invisible and present an
abstraction of an atomic memory system?
There are several definitions of coherence that have appeared in textbooks and in published
papers, and we do not wish to present all of them. Instead, we present the definition we prefer for
its insight into the design of coherence protocols. In the sidebar, we discuss alternative definitions
and how they relate to our preferred definition.
We define coherence through the single-writer–multiple-reader (SWMR) invariant. For
any given memory location, at any given moment in time, there is either a single core that may
write it (and that may also read it) or some number of cores that may read it. Thus, there is
never a time when a given memory location may be written by one core and simultaneously
either read or written by any other cores. Another way to view this definition is to consider, for
each memory location, that the memory location’s lifetime is divided up into epochs. In each
epoch, either a single core has read-write access or some number of cores (possibly zero) have
read-only access. Figure 2.3 illustrates the lifetime of an example memory location, divided into
four epochs that maintain the SWMR invariant.

```txt
single-writer-multiple-reader SWMR invariant -> (location, moment) -> 1 core can write OR multiple cores can read -> NEVER both
```

In addition to the SWMR invariant, coherence requires that the value of a given memory
location is propagated correctly. To explain why values matter, let us reconsider the example
in Figure 2.3. Even though the SWMR invariant holds, if during the first read-only epoch
Cores 2 and 5 can read different values, then the system is not coherent. Similarly, the system
is incoherent if Core 1 fails to read the last value written by Core 3 during its read-write epoch
or any of Cores 1, 2, or 3 fail to read the last write performed by Core 1 during its read-write
epoch.
Thus, the definition of coherence must augment the SWMR invariant with a data value
invariant that pertains to how values are propagated from one epoch to the next. This invariant
states that the value of a memory location at the start of an epoch is the same as the value of the
memory location at the end of its last read-write epoch.

```txt
SWMR can be broken:
  - Different readers seeing different values in a read-only epoch
  - Missing the final write of a read-write epoch:
    - Suppose Core 3 writes 1, then 2, then 3 during its read-write epoch.
    - If Core 1 later reads 2 instead of 3, the last write from that read-write epoch did not propagate.
  - Missing a previous writer's final update:
    - If Core 1 finishes a read-write epoch ending with value 9,
    - and Cores 1, 2, or 3 later read that location without an intervening write
    - and see an older value instead of 9, coherence fails.
value -> propagate correctly
  - During a read-write epoch, the single writer can change the value several times, ending with some final value V_end
  - When the next epoch begins—whether a read-only epoch or another core's read-write epoch—the starting value of that address must be that same V_end
```

There are other interpretations of these invariants that are equivalent. One notable example
[5] interpreted the SMWR invariants in terms of tokens. The invariants are as follows.
For each memory location, there exists a fixed number of tokens that is at least as large as the
number of cores. If a core has all of the tokens, it may write the memory location. If a core has
one or more tokens, it may read the memory location. At any given time, it is thus impossible
for one core to be writing the memory location while any other core is reading or writing it.

```txt
  - tokens N >= T (num of cores)
  - to write, a core needs T tokens, no other core can read or write
  - to read, a core needs 1 token, so multiple core can read
  * this is an imaginary proof device, not real circuit
```

```txt
Coherence invariants
1. Single-Writer, Multiple-Read (SWMR) Invariant. For any memory location A, at
any given time, there exists only a single core that may write to A (and can also read it)
or some number of cores that may only read A.
2. Data-Value Invariant. The value of the memory location at the start of an epoch is the
same as the value of the memory location at the end of the its last read-write epoch.
```

2.4.1 MAINTAINING THE COHERENCE INVARIANTS
The coherence invariants presented in the previous section provide some intuition into how
coherence protocols work. The vast majority of coherence protocols, called “invalidate protocols,”
are designed explicitly to maintain these invariants. If a core wants to read a memory location,
it sends messages to the other cores to obtain the current value of the memory location and to
ensure that no other cores have cached copies of the memory location in a read-write state. These
messages end any active read-write epoch and begin a read-only epoch. If a core wants to write
to a memory location, it sends messages to the other cores to obtain the current value of the
memory location, if it does not already have a valid read-only cached copy, and to ensure that no
other cores have cached copies of the memory location in either read-only or read-write states.
These messages end any active read-write or read-only epoch and begin a new read-write epoch.
This primer’s chapters on cache coherence (Chapters 6–9) expand greatly upon this abstract
description of invalidate protocols, but the basic intuition remains the same.

```txt
invalidate protocols -> maintain invariants
  -> read -> messages to other cores -> no cached copies in read-write state -> end read-write epoch -> start read-only epoch
  -> write -> messages to other cores -> obtain current value -> no other cores have cached copies of read-only or read-write states -> end any active read-write or read-only epoch -> begin a new read-write epoch

- an invalidate message ends a cache-line epoch, not a core's ability to finish its instructions.
```

2.4.2 THE GRANULARITY OF COHERENCE
A core can perform loads and stores at various granularities, often ranging from 1–64 bytes. In
theory, coherence could be performed at the finest load/store granularity. However, in practice,
coherence is usually maintained at the granularity of cache blocks. That is, the hardware enforces
coherence on a cache block by cache block basis. In practice, the SWMR invariant is likely to
be that, for any block of memory, there is either a single writer or some number of readers. In
typical systems, it is not possible for one core to be writing to the first byte of a block while
another core is writing to another byte within that block. Although cache-block granularity is
common, and it is what we assume throughout the rest of this primer, one should be aware that
there have been protocols that have maintained coherence at finer and coarser granularities.

```txt
granularity -> cache unit size -> cache block -> block of memory -> SWMR for that block
```

Sidebar: Consistency-Like Definitions of Coherence
Our preferred definition of coherence defines it from an implementation
perspective—specifying hardware-enforced invariants regarding the access permissions of
different cores to a memory location and the data values passed between cores.
There exists another class of definitions that defines coherence from a programmer’s
perspective, similar to how memory consistency models specify architecturally visible orderings
of loads and stores.

```txt
  - implementation perspective -> coherence invariants -> close to hardware
  - programmer's perspective -> load/store visibility -> close to memory consistency model
```

One consistency-like approach to specifying coherence is related to the definition
of sequential consistency. Sequential consistency (SC), a memory consistency model that
we discuss in great depth in Chapter 3, specifies that the system must appear to execute
all threads’ loads and stores to all memory locations in a total order that respects the program
order of each thread. Each load gets the value of the most recent store in that total
order. A definition of coherence that is analogous to the definition of SC is that a coher
ent system must appear to execute all threads’ loads and stores to a single memory location
in a total order that respects the program order of each thread. This definition highlights
an important distinction between coherence and consistency in the literature: coherence is
specified on a per-memory location basis, whereas consistency is specified with respect to all
memory locations. It is worth noting that any coherence protocol that satisfies the SWMR
and data-value invariants (combined with a pipeline that does not reorder accesses to any
specific location) is also guaranteed to satisfy this consistency-like definition of coherence.
(However, the converse is not necessarily true.)

```txt
  - sequential consistency -> all threads' loads and stores to ALL memory locations -> total order respects program order of each thread
  - load -> get value of most recent store
  - SWMR + data value invariants -> sequential consistency
```

Another definition [1, 2] of coherence defines coherence with two invariants: (1) every
store is eventually made visible to all cores and (2) writes to the same memory location
are serialized (i.e., observed in the same order by all cores). IBM takes a similar view in the
Power architecture [4], in part to facilitate implementations in which a sequence of stores
by one core may have reached some cores (their values visible to loads by those cores) but
not other cores. Invariant 2 is equivalent to the consistency-like definition we described
earlier. In contrast to invariant 2, which is a safety invariant (bad things must not happen),
invariant 1 is a liveness invariant (good things must eventually happen).
Another definition of coherence, as specified by Hennessy and Patterson [3], consists
of three invariants: (1) a load to memory location A by a core obtains the value of the
previous store to A by that core, unless another core has stored to A in between; (2) a load
to A obtains the value of a store S to A by another core if S and the load “are sufficiently
separated in time” and if no other store occurred between S and the load; and (3) stores to
the same memory location are serialized (same as invariant 2 in the previous definition).
Like the previous definition, this set of invariants captures both safety and liveness.

```txt
IBM Power's invariants:
  - every store -> eventually -> visible to all cores (liveness: good thing eventually happens)
  - write to same memory location -> serialized (safety: bad thing not happens)

Hennessy and Patterson:
  - store -> load -> obtain value -> sufficiently separated in time
  - store -> load -> obtain value -> no other store in between
  - stores -> same location -> serialized
```

- About translation lookaside buffer

```md
### 1. What `f` and `d` Mean

In classic virtual memory diagrams (and OS/architecture notation):

- **`p` (Page number / VPN):** Which **virtual page** the address is in.
- **`f` (Frame number / PFN):** Which **physical page frame** in RAM actually holds that page.
- **`d` (Displacement / Offset):** The exact byte offset **within** the page/frame. Because a virtual page and a physical frame have the exact same size (for example, 4 KB), `d` does not change during translation—the final physical address is **`f` combined with `d**`.

---

### 2. How Virtual Addresses Got Involved—and Why We Need Translation

Without virtual memory, programs would use **physical addresses** directly. That creates major problems on a multiprogrammed computer:

- **Collisions:** Two programs compiled to use address `0x1000` would overwrite each other's memory.
- **Lack of isolation:** One buggy or malicious program could read or corrupt another program's or the OS's memory.
- **Fragmentation & size limits:** A program might need a large contiguous range even when free physical RAM is scattered across non-contiguous frames, or exceed physical RAM altogether.

**Virtual addresses** solve this by giving every process its own clean, private address space. **Address translation** is the mapping mechanism (using page tables maintained by the OS) that turns a program's virtual page `p` into a real physical frame `f` in RAM and enforces read/write/execute permissions.

---

### 3. How the TLB and Cache Are Related

They store completely different things, but work together on every memory access:

| Component      | What It Stores                                                        | What It Answers                                     |
| -------------- | --------------------------------------------------------------------- | --------------------------------------------------- |
| **TLB**        | Recent **address translations** (`p` $\rightarrow$ `f` + permissions) | _"Where in physical RAM is virtual page `p`?"_      |
| **Data Cache** | Recent **data blocks/lines** from memory                              | _"Do I already have the data for this cache line?"_ |

#### How They Interact on a Load or Store

1. **Virtual address enters the core:** The instruction specifies a virtual address (`p` + `d`).
2. **TLB translates `p` $\rightarrow$ `f`:** The core checks the TLB for `p` (doing a page-table walk only on a TLB miss) to get physical frame `f`, forming the physical address (`f` + `d`).
3. **Cache checks for the data:** With a **physically addressed data cache** (as in your earlier quote), the cache uses the physical address (`f` + `d`) to check if the requested cache line is already stored locally:

- **Cache hit:** Reads from or writes to (write-back marks dirty) the local cache line directly.
- **Cache miss:** The cache controller uses the physical address to request the block over the interconnect/coherence protocol and stores the fetched line in the cache for future accesses.

In short: **the TLB resolves _where_ in physical memory a page lives (`f`), while the cache keeps _copies of the data_ from those physical addresses so repeated reads and writes don't have to hit main memory.**
```
