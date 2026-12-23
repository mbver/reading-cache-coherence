Memory consistency
(consistency, memory consistency model, or memory model) is a precise, architecturally visible
definition of shared memory correctness. Consistency definitions provide rules about loads and
stores (or memory reads and writes) and how they act upon memory.

Shared memory consistency
models, however, concern the loads and stores of multiple threads and usually allow many correct
executions while disallowing many (more) incorrect ones.

```tx
Memory consistency => shared memory correctness => rules about loads and stores (memory reads and writes) => multithreaded => allow/disallow
```

The microarchitecture—the hardware design of the processor cores and the shared memory
system—must enforce the desired consistency model. As part of this consistency model support, the hardware provides cache coherence (or coherence).

```txt
hardware design => cache coherence => support consistency
```

In a shared-memory system
with caches, the cached values can potentially become out-of-date (or incoherent) when one of
the processors updates its cached value. Coherence seeks to make the caches of a shared-memory
system as functionally invisible as the caches in a single-core system; it does so by propagating a
processor’s write to other processors’ caches. It is worth stressing that unlike consistency which
is an architectural specification that defines shared memory correctness, coherence is a means to
supporting a consistency model

```txt
caches => 1 processor updates => out-of-date cached values => propagate to other processors' caches
```

Access to stale data (incoherence) is prevented using a coherence protocol, which is a
set of rules implemented by the distributed set of actors within a system. Coherence protocols
come in many variants but follow a few themes, as developed in Chapters 6–9. Essentially, all
of the variants make one processor’s write visible to the other processors by propagating the
write to all caches, i.e., keeping the calendar in sync with the online schedule. But protocols
differ in when and how the syncing happens. There are two major classes of coherence protocols.
In the first approach, the coherence protocol ensures that writes are propagated to the caches
synchronously. When the online schedule is updated, the coherence protocol ensures that the
student’s calendar is updated as well. In the second approach, the coherence protocol propagates
writes to the caches asynchronously, while still honoring the consistency model. The coherence
protocol does not guarantee that when the online schedule is updated, the new value will have
propagated to the student’s calendar as well; however, the protocol does ensure that the new
value is propagated before the text message reaches her mobile phone. This primer focuses on
the first class of coherence protocols (Chapters 6–9) while Chapter 10 discusses the emerging
second class.

```txt
coherence protocol => set of rules => propagating write to all caches => when & how syncing happens =>
  -> synchronous
  -> asynchronous
```

Chapter 6 presents the big picture of cache coherence protocols and sets the stage for the
subsequent chapters on specific coherence protocols. This chapter covers issues shared by most
coherence protocols, including the distributed operations of cache controllers and memory controllers
and the common MOESI coherence states: modified (M), owned (O), exclusive (E),
shared (S), and invalid (I). Importantly, this chapter also presents our table-driven methodology
for presenting protocols with both stable (e.g., MOESI) and transient coherence states. Transient
states are required in real implementations because modern systems rarely permit atomic
transitions from one stable state to another (e.g., a read miss in state Invalid will spend some
time waiting for a data response before it can enter state Shared). Much of the real complexity
in coherence protocols hides in the transient states, similar to how much of processor core
complexity hides in micro-architectural states.

```txt
- stable coherence states: MOESI: Modified, Owned, Exclusive, Shared, Invalid -> real implementation -> rarely permit atomic transition ->  (waiting between Invalid and Shared) -> transient states -> real complexity in coherence protocols
```

Chapter 7 covers snooping cache coherence protocols, which initially dominated the commercial
market. At the hand-wave level, snooping protocols are simple. When a cache miss occurs,
a core’s cache controller arbitrates for a shared bus and broadcasts its request. The shared
bus ensures that all controllers observe all requests in the same order and thus all controllers can
coordinate their individual, distributed actions to ensure that they maintain a globally consistent
state. Snooping gets complicated, however, because systems may use multiple buses and
modern buses do not atomically handle requests. Modern buses have queues for arbitration and
can send responses that are unicast, delayed by pipelining, or out-of-order. All of these features
lead to more transient coherence states. Chapter 7 concludes with case studies of the Sun
UltraEnterprise E10000 and the IBM Power5.

```txt
snooping protocol -> cache miss -> core's cache controller -> shared bus -> broadcast request -> all controllers observe all requests in same order -> coordinate actions -> globally consistent state
modern systems -> complicated -> multiple buses, not handle request atomically -> responses are unicast, delayed by pipelining or out-of-order -> more transient coherence states
```

Chapter 8 delves into directory cache coherence protocols that offer the promise of scaling
to more processor cores and other actors than snooping protocols that rely on broadcast.
There is a joke that all problems in computer science can be solved with a level of indirection.
Directory protocols support this joke: A cache miss requests a memory location from the next
level cache (or memory) controller, which maintains a directory that tracks which caches hold
which locations. Based on the directory entry for the requested memory location, the controller
sends a response message to the requestor or forwards the request message to one or more actors
currently caching the memory location. Each message typically has one destination (i.e.,
no broadcast or multicast), but transient coherence states abound as transitions from one stable
coherence state to another stable one can generate a number of messages proportional to the
number of actors in the system. This chapter starts with a basic MSI directory protocol and then
refines it to handle the MOESI states E and O, distributed directories, less stalling of requests,
approximate directory entry representations, and more. The chapter also explores the design of
the directory itself, including directory caching techniques. The chapter concludes with case
studies of the old SGI Origin 2000 and the newer AMD HyperTransport, HyperTransport
Assist, and Intel QuickPath Interconnect (QPI).

```txt
cache miss -> next level -> cache controller -> directory -> which caches hold which locations -> entry -> response message/forward request
transient states -> more messages
MSI directory protocol -> MOESI
```

Chapter 9 deals with some, but not all, of the advanced topics in coherence. For ease of
explanation, the prior chapters on coherence intentionally restrict themselves to the simplest
system models needed to explain the fundamental issues. Chapter 9 delves into more complicated
system models and optimizations, with a focus on issues that are common to both snooping
and directory protocols. Initial topics include dealing with instruction caches, multilevel
caches, write-through caches, translation lookaside buffers (TLBs), coherent direct memory access
(DMA), virtual caches, and hierarchical coherence protocols. Finally, the chapter delves
into performance optimizations (e.g., targeting migratory sharing and false sharing) and a new
protocol family called Token Coherence that subsumes directory and snooping coherence.

```txt
instruction caches, multilevel caches, write-through caches, translation lookaside buffers, coherent direct memory access, virtual caches, hierarchical coherence protocols
```

Modern computer systems are predominantly heterogeneous. A mobile phone processor today
not only contains a multicore CPU, it also has a GPU and other accelerators (e.g., neural network
hardware). In the quest for programmability, such heterogeneous systems are starting to
support shared memory. Chapter 10 deals with consistency and coherence for such heterogeneous
processors.
The chapter starts by focusing on GPUs, arguably the most popular accelerators today.
The chapter observes that GPUs originally chose not to support hardware cache coherence,
since GPUs are designed for embarrassingly parallel graphics workloads that do not synchronize
or share data all that much. However, the absence of hardware cache coherence leads to programmability
and/or performance challenges when GPUs are used for general-purpose workloads
with fine-grained synchronization and data sharing. The chapter discusses in detail some of
the promising coherence alternatives that overcome these limitations—in particular, explaining
why the candidate protocols enforce the consistency model directly rather than implementing
coherence in a consistency-agnostic manner. The chapter concludes with a brief discussion on
consistency and coherence across CPUs and the accelerators.

```txt
heterogeneous -> multicore cpu + accelerators: gpu, neural network hardware -> shared memory
GPU -> no cache coherence -> alternatives -> direct consistency
```

SPECIFYING AND VALIDATING MEMORY
CONSISTENCY MODELS AND CACHE COHERENCE
Consistency models and coherence protocols are complex and subtle. Yet, this complexity must
be managed to ensure that multicores are programmable and that their designs can be validated.
To achieve these goals, it is critical that consistency models are specified formally. A formal
specification would enable programmers to clearly and exhaustively (with tool support) understand
what behaviors are permitted by the memory model and what behaviors are not. Second,
a precise formal specification is mandatory for validating implementations.
Chapter 11 starts by discussing two methods for specifying systems—axiomatic and
operational—focusing on how these methods can be applied for consistency models and coherence
protocols. Then the chapter goes over techniques for validating implementations—
including processor pipeline and coherence protocol implementations—against their specification.
The chapter discusses both formal methods and informal testing.

```txt
consistency models + coherence protocols specifications -> formal -> validate + understand implementations
```

Question 1: In a system that maintains sequential consistency, a core must issue coherence
requests in program order. True or false?

1. **Sequential Consistency (SC) is a promise about results, not how hardware does the work.**

- **The Promise:** Every core sees the same single global timeline of reads and writes, and each core's own instructions appear in that timeline in their exact **program order**.

2. **Sending a coherence request early $\neq$ executing the instruction early.**

- A coherence request is just asking the bus for permission or data ahead of time (like pre-fetching ingredients before you cook).
- The core still **commits** (finalizes) the instructions in **program order**.

3. **If pre-fetching causes a conflict, the hardware throws it away and retries.**

- If another core changes that memory before it's time to commit, the core cancels its early work and re-fetches—so the final result still obeys **program order**.

---

**In one sentence:**
Hardware can **ask for data** out of order to save time, as long as it **finalizes instructions** in program order.

```txt
In that single global commit timeline, every core's own commits must appear in the exact order that core wrote them in its program.
```

---

Question 2: The memory consistency model specifies the legal orderings of coherence transactions.
True or false? (Section 3.8)

### Answer: **False**

The **memory consistency model** defines rules for **architecturally visible memory operations** (loads and stores in programs), **not** for **coherence transactions** (low-level protocol messages like `GetS`, `GetM`, or invalidations used to implement coherence).

### Why It Is False

- **Consistency = program-level load/store behavior:** It specifies what values loads are allowed to return and how operations across addresses can appear ordered to software.
- **Coherence transactions = implementation mechanism:** Cache coherence protocols are largely **consistency-agnostic** building blocks. Different coherence transaction orderings—or different coherence protocols altogether—can support the same consistency model, and the same coherence protocol can even be used under different consistency models.

### In Plain Terms

A consistency model tells you **what the memory system must look like to a program**, not **what order coherence messages must travel on the interconnect**.

---

Question 3: To perform an atomic read–modify–write instruction (e.g., test-and-set), a core
must always communicate with the other cores. True or false? (Section 3.9)

### Answer: **False**

A core does **not** always need to communicate with other cores over the interconnect to perform an atomic read–modify–write (RMW) instruction.

### Why It Is False

If the core's cache **already holds the target cache block in a writable/exclusive state** (such as `Modified` or `Exclusive` in a write-back coherence protocol), it already has exclusive ownership of that block. It can read the value, modify it, and write it back locally without sending a new coherence request to other cores.

Communication with other cores is only needed when the core **lacks** the necessary permission or block (for example, the block is `Invalid` or `Shared` elsewhere, so the core must first obtain exclusive ownership and invalidate other copies).

### What the Question Means in Plain Terms

- **Atomic read–modify–write (RMW):** An instruction (like `test-and-set`, `compare-and-swap`, or `fetch-and-add`) that reads a memory location, computes a new value, and writes it back as an indivisible step so no other core's conflicting write intervenes in between.
- **"Must always communicate":** Claiming that every single RMW requires traffic or coordination with other cores—which is false whenever the local cache already has exclusive ownership of the cache line.

---

Question 4: In a TSO system with multithreaded cores, threads may bypass values out of the
write buffer, regardless of which thread wrote the value. True or false? (Section 4.4)

In plain words, the question is asking:

**"If two hardware threads share the same CPU core and write buffer, can Thread B read a value that Thread A just wrote while that value is still sitting in the private write buffer (before it reaches the shared cache/memory)?"**

### Breaking Down the Terms

- **TSO (Total Store Order):** The memory consistency model used by x86/x86-64. It allows each thread to queue its outgoing writes in a private FIFO **write buffer** instead of stalling until the write hits cache.
- **Multithreaded cores (e.g., SMT / Hyper-Threading):** One physical CPU core running two or more hardware threads at the same time, sharing physical structures like the write buffer.
- **Bypass values out of the write buffer (store-to-load forwarding):** When a thread reads an address (`Load X`) right after writing to it (`Store X = 5`), instead of waiting for `5` to drain out of the write buffer into cache, the core grabs `5` directly ("bypasses" it) from the write buffer.
- **Regardless of which thread wrote the value:** Whether the core is allowed to forward _Thread A's_ buffered write to _Thread B's_ load just because they share the same physical buffer.

---

### Answer: **False**

A thread can **only** bypass its **own** buffered writes—never another thread's.

### Why It Breaks TSO If Allowed

In TSO, a write in a write buffer is **not globally visible yet**—it only becomes visible to the rest of the system when it drains into the coherent cache.

- If **Thread B** (on the same core) could read **Thread A's** buffered write early, Thread B would see the new value **before** **Thread C** (on another core) could possibly see it.
- That violates TSO's rule that all threads must observe stores entering global memory in one consistent order (no thread gets an "early peek" at another thread's un-drained store).

To prevent this, hardware tags each write-buffer entry with a **Thread ID** (or splits the buffer per thread) so store-to-load forwarding (bypassing) only happens when `load.thread_id == store.thread_id`.

---

Question 5: A programmer who writes properly synchronized code relative to the high-level
language’s consistency model (e.g., Java) does not need to consider the architecture’s memory
consistency model. True or false? (Section 5.9)

In plain words, the question is asking:

**"If a programmer follows the synchronization and memory-model rules of a high-level language (such as Java's `volatile`, `synchronized`, or `Atomic*` operations), can they write code without worrying about whether the CPU runs on x86 (TSO), ARM (weak ordering), or RISC-V?"**

### Answer: **True**

In _A Primer on Memory Consistency and Cache Coherence_ (Section 5.9, _High-Level Languages and Hardware Consistency_), a programmer writing properly synchronized code relative to the language's consistency model **does not** need to reason about the underlying hardware memory model.

### Why It Is True

- **The compiler and runtime bridge the gap:** The language implementation (compiler, JIT, runtime libraries) translates high-level synchronization operations (like Java `volatile` reads/writes, `monitorenter`/`monitorexit`, or `VarHandle` fences) into the exact hardware instructions and memory barriers/fences required by the target CPU architecture.
- **Portability by design:** High-level memory models exist so software engineers can write portable concurrent programs without hand-tuning `dmb`/`isb` or `mfence` instructions for every processor family.

---

Question 6: In an MSI snooping protocol, a cache block may only be in one of three coherence
states. True or false? (Section 7.2)

In plain words, the question is asking:

**"In an MSI cache snooping protocol, can a cache block ever be in any state other than Modified, Shared, or Invalid?"**

### Breaking Down the Terms

- **MSI snooping protocol:** A cache coherence protocol where cores snoop a shared interconnect and track cache blocks across three classic states:
- **M (Modified):** The local cache has the only up-to-date copy and may differ from main memory.
- **S (Shared):** One or more caches hold clean, up-to-date copies matching main memory.
- **I (Invalid):** The local cache copy is stale or absent and cannot be read or written.

- **Coherence states:** The state metadata tracked per cache block to govern read/write permissions and responses to snooped requests.

---

### Answer: **False**

In _A Primer on Memory Consistency and Cache Coherence_ (Section 7.2, _Baseline MSI Snooping Protocol_), a cache block is **not** restricted to only those three states—even for the simple MSI protocol.

### Why It Is False

- **Transient states exist during in-flight transactions:** Because interconnects and memory responses are not instantaneous, moving from one stable state (`M`, `S`, `I`) to another requires **transient states** while a cache controller waits for data or acknowledgments (for example, waiting for data after requesting a block from `I` to `S` or `I` to `M`, or waiting while upgrading from `S` to `M`).
- **Handling interleaved snoops:** While a block is in a transient state, other cores can still broadcast snooped requests for that same address. Transient states track exactly what the controller is waiting on and how it must respond or stall/retry until the transition completes.

### In Plain Terms

**M, S, and I** are the **stable states** when no transition is in progress; real MSI implementations also need **transient states** while a coherence request is mid-flight.

---

Question 7: A snooping cache coherence protocol requires the cores to communicate on a bus.
True or false? (Section 7.6)

In plain words, the question is asking:

**"Does snooping cache coherence require cores to be connected by a literal physical shared bus for all communication?"**

### Breaking Down the Terms

- **Snooping cache coherence protocol:** A coherence scheme where cache controllers broadcast requests to all other cores/controllers and "snoop" incoming requests to keep cached copies coherent.
- **Bus:** Traditionally, a shared physical wire/channel where one sender broadcasts at a time and all receivers see signals on the shared medium.

---

### Answer: **False**

In _A Primer on Memory Consistency and Cache Coherence_ (Section 7.6, _Optimizations to the Bus Interconnection Network_), a snooping protocol does **not** require a physical bus.

### Why It Is False

- **Data does not need a bus:** Data responses (which carry large cache blocks) can travel over a separate, non-bus interconnect (such as a switched or point-to-point network) to avoid tying up the coherence path.
- **Logical ordering vs. physical wires:** What snooping really needs is a **logical bus** (or total broadcast/serialization order) for coherence requests so every cache sees requests in a consistent order—even if the underlying hardware uses a switched, ring, or mesh interconnect rather than a single physical bus.

### In Plain Terms

Snooping requires **broadcast visibility and request ordering**, not a literal physical bus for all traffic.

In plain words, the question is asking:

**"Because many GPUs do not keep all their caches automatically coherent in hardware the way CPUs do, does that mean a GPU cannot define or enforce a memory consistency model?"**

### Breaking Down the Terms

- **Hardware cache coherence:** Hardware mechanisms that automatically keep multiple caches seeing consistent updates for the same memory address (for example, invalidating stale copies or forwarding modified lines). Historically, many GPUs omit full hardware cache coherence across all cache levels/workgroups to save chip area, power, and complexity across thousands of threads.
- **Memory consistency model:** The rules governing how memory reads and writes across threads and addresses can be observed and ordered—and what synchronization operations (like fences/barriers or scoped atomics) are required to enforce those rules.

---

### Answer: **False**

In _A Primer on Memory Consistency and Cache Coherence_ (Section 10.1, _GPU Consistency and Coherence_), a GPU **can** enforce a memory consistency model even without full hardware cache coherence.

### Why It Is False

- **Consistency does not require automatic hardware coherence:** As seen earlier in the course/book, memory consistency is about ordering and visibility rules for loads and stores—not a single required hardware mechanism.
- **Software/compiler/explicit synchronization bridges the gap:** When hardware does not automatically maintain coherence across caches, the consistency model relies on explicit programmer/compiler synchronization (such as memory fences/barriers, cache flushes/invalidations, or scope-specific atomics/operations) to make writes visible and order memory operations when needed.
- **GPUs do have formal consistency models:** GPU programming models (such as CUDA, OpenCL, and Vulkan/SPIR-V memory models) define explicit memory consistency rules—often with **scopes** (e.g., thread, workgroup/CTA, device/GPU, system) so programs only pay coherence/ordering overhead where threads actually share data.
