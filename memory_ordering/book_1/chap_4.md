Processor cores have long used write (store) buffers to hold committed (retired) stores until the
rest of the memory system could process the stores. A store enters the write buffer when the
store commits, and a store exits the write buffer when the block to be written is in the cache in a
read-write coherence state. Significantly, a store can enter the write buffer before the cache has
obtained read-write coherence permissions for the block to be written; the write buffer thus hides
the latency of servicing a store miss. Because stores are common, being able to avoid stalling on
most of them is an important benefit. Moreover, it seems sensible to not stall the core because
the core does not need anything, as the store seeks to update memory but not core state.

```txt
  write buffer -> committed stores -> exits -> written in cache -> read-write coherent state
  enter write buffer -> before obtaining read-write permission -> hide latency -> miss
  stores -> common -> avoid stalling -> update memory -> not core state
```

For a single-core processor, a write buffer can be made architecturally invisible by ensuring
that a load to address A returns the value of the most recent store to A even if one or more stores
to A are in the write buffer. This is typically done by either bypassing the value of the most recent
store to A to the load from A, where “most recent” is determined by program order, or by stalling
a load of A if a store to A is in the write buffer.

```txt
single core -> load A -> most recent store to A -> bypassing value -> program order -> architecturally invisible
```

When building a multicore processor, it seems natural to use multiple cores, each with
its own bypassing write buffer, and assume that the write buffers continue to be architecturally
invisible.

```txt
multicore -> its own write buffer -> bypassing -> architecturally invisible
```

This assumption is wrong. Consider the example code in Table 4.1 (which is the same
as Table 3.3 in the previous chapter). Assume a multicore processor with in-order cores, where
each core has a single-entry write buffer and executes the code in the following sequence.
• Core C1 executes store S1, but buffers the newly stored NEW value in its write buffer.
• Likewise, core C2 executes store S2 and holds the newly stored NEW value in its write
buffer.
• Next, both cores perform their respective loads, L1 and L2, and obtain the old values of 0.
• Finally, both cores’ write buffers update memory with the newly stored values NEW.

The net result is that (r1, r2) = (0, 0). As we saw in the previous chapter, this is an execution
result forbidden by SC. Without write buffers, the hardware is SC, but with write buffers, it is
not, making write buffers architecturally visible in a multicore processor

```txt
  core 1: x = 1, load y; core 2: y = 1, load x
  stores are in write buffer and load x and load y can return 0,0 -> forbidden in SC -> write buffers -> visible
```

One response to write buffers being visible would be to turn them off, but vendors have
been loath to do this because of the potential performance impact. Another option is to use
aggressive, speculative SC implementations that make write buffers invisible again, but doing
so adds complexity and can waste power to both detect violations and handle mis-speculations.
The option chosen by SPARC and later x86 was to abandon SC in favor of a memory
consistency model that allows straightforward use of a first-in–first-out (FIFO) write buffer at
each core. The new model, TSO, allows the outcome “(r1, r2) = (0, 0).” This model astonishes
some people but, it turns out, behaves like SC for most programming idioms and is well defined
in all cases.

```txt
  write buffers -> visible
    -> turn them off -> performance impact
    -> speculative SC -> complexity -> waste power -> detect/handle mis-speculation
    -> abandon SC -> allow (0,0) -> FIFO write buffer at each core -> SC-like behavior
```

4.2 BASIC IDEA OF TSO/X86
As execution proceeds, SC requires that each core preserves the program order of its loads and
stores for all four combinations of consecutive operations:
• Load ! Load
• Load ! Store
• Store ! Store
• Store ! Load /* Included for SC but omitted for TSO */
TSO includes the first three constraints but not the fourth. This omission does not matter
for most programs. Table 4.2 repeats the example program of Table 3.1 in the previous chapter.
In this case, TSO allows the same executions as SC because TSO preserves the order of core
C1’s two stores and core C2’s two (or more) loads. Figure 4.1 (the same as Figure 3.2 in the
previous chapter) illustrates the execution of this program.

```txt
SC preserve order of load/load, load/store, store/store and store/load
TSO skip store/load order: load can be reordered before store, i.e: program order can be inverse in this case.

- example works correctly
  - core 1: data = 1, ready = 1
  - core 2: if ready, load data
  because store/store order preserves, so data = 1 when read=1
```

More generally, TSO behaves the same as SC for common programming idioms that
follow:
• C1 loads and stores to memory locations D1, . . ., Dn (often data),
• C1 stores to F (often a synchronization flag) to indicate that the above work is complete,
• C2 loads from F to observe the above work is complete (sometimes spinning first and
often using a RMW instruction), and
• C2 loads and stores to some or all of the memory locations D1, . . ., Dn.

```txt
  - idioms: the READY flag
    - C1: load and store to multiple locations D1..Dn
    - C1: store flag READY, indicate the work is complete
    - C2: load flag READY, check if it is complete
    - C2: load and stores to multiple locations D1..Dn
```

Programmers (or compilers) can prevent the execution in Figure 4.2d by inserting a
FENCE instruction between S1 and L1 on core C1 and between S2 and L2 on core C2. Executing
a FENCE on core Ci ensures that Ci’s memory operations before the FENCE (in program
order) get placed in memory order before Ci’s memory operations after the FENCE. FENCEs
(a.k.a. memory barriers) are rarely used by programmers using TSO because TSO “does the
right thing” for most programs. Nevertheless, FENCEs play an important role for the relaxed
models discussed in the next chapter.

```txt
  - prevent (0,0): insert a FENCE between store and load, so load happens after store in program order
  - for TSO, it is not needed, because it fits the idioms
  - for relaxed memory system -> very important
```

TSO does allow some non-intuitive execution results. Table 4.3 illustrates a modified
version of the program in Table 4.1 in which cores C1 and C2 make local copies of x and y,
respectively. Many programmers might assume that if both r2 and r4 equal 0, then r1 and r3
should also be 0 because the stores S1 and S2 must be inserted into memory order after the
loads L2 and L4. However, Figure 4.3 illustrates an execution that shows r1 and r3 bypassing
the value NEW from the per-core write buffers. In fact, to preserve single-thread sequential
semantics, each core must see the effect of its own store in program order, even though the store
is not yet observed by other cores. Thus, under all TSO executions, the local copies r1 and r3
will always be set to the NEW value.

```txt
  local load -> bypass from write buffer -> last store value
```

```txt
- WE treat SC like a black box. the core is allowed to execute out of order and speculate but the internal mechanism
- like reorder buffer and cache coherent system will preserve the program order as these operations commit
- adding write buffer and TSO relax 1 SC constraint: store/load ordering doesn't need to be preserved but it's fine
- for most programming idioms, we only need the first 3 constraints of SC
```

A TSO execution requires the following.

1. All cores insert their loads and stores into the memory order <m respecting their program
   order, regardless of whether they are to the same or different addresses (i.e., a==b or a!=b).

```txt
  L(a) <p L(b) => L(a) <m L(b)
  L(a) <p S(b) => L(a) <m S(b)
  S(a) <p S(b) => S(a) <m S(b)
  S(a) <p L(b) => S(a) <m L(b) => relaxed: FIFO write buffer
```

2. Every load gets its value from the last store before it to the same address:
   • Value of L(a) = Value of MAX <m {S(a) | S(a) <m L(a)} /* Change 2: Need
   Bypassing */
   • Value of L(a) = Value of MAX <m {S(a) | S(a) <m L(a) or S(a) <p L(a)}
   This last mind-bending equation says that the value of a load is the value of the last store
   to the same address that is either (a) before it in memory order or (b) before it in program order
   (but possibly after it in memory order), with option (b) taking precedence (i.e., write buffer
   bypassing overrides the rest of the memory system).

```txt
  - get last store
    - load-store -> <m preserves <p
    - store-load => write-buffer bypassing -> even load is re-order, it gets latest value from write-buffer
```

3. Part (1) must be augmented to define FENCEs: /* Change 3: FENCEs Order Everything
   _/
   • If L(a) <p FENCE)L(a) <m FENCE /_ Load ! FENCE _/
   • If S(a) <p FENCE)S(a) <m FENCE /_ Store ! FENCE _/
   • If FENCE <p FENCE)FENCE <m FENCE /_ FENCE ! FENCE _/
   • If FENCE <p L(a))FENCE <m L(a) /_ FENCE ! Load _/
   • If FENCE <p S(a))FENCE <m S(a) /_ FENCE ! Store

```txt
  program order is preserved in memory order
  Load-FENCE, Store-FENCE, FENCE-FENCE, FENCE-LOAD, FENCE-STORE
```

Because TSO already requires all but the Store!Load order, one can alternatively define
TSO FENCEs as only ordering:
• If S(a) <p FENCE)S(a) <m FENCE /* Store ! FENCE _/
• If FENCE <p L(a))FENCE <m L(a) /_ FENCE ! Load */

```txt
  TSO FENCE: only need
  Store-FENCE, FENCE-Load => for Store-FENCE-Load => rarely needed
```

We choose to have TSO FENCEs redundantly order everything because doing so does
not hurt and makes them like the FENCEs we define for more relaxed models in the next
chapter.

The implementation story for TSO/x86 is similar to SC with the addition of per-core FIFO
write buffers. Figure 4.4a updates the switch of Figure 3.4 to accommodate TSO and operates
as follows.
• Loads and stores leave each core in that core’s program order <p.
• A load either bypasses a value from the write buffer or awaits the switch as before.
• A store enters the tail of the FIFO write buffer or stalls the core if the buffer is full.
• When the switch selects core Ci, it performs either the next load or the store at the head
of the write buffer.

```txt
  core -> instructions -> program order -> memory order?
                                      -> load -> need switch -> no change
                                      -> store -> enter FIFO buffer -> younger instructions can be re-ordered
  - switch -> might choose next load or top of write-buffer
```

In Section 3.7, we showed that, for SC, the switch can be replaced by a cache coherent
memory system and then argued that cores could be speculative and/or multithreaded and that
nonbinding prefetches could be initiated by cores, caches, or software.
As illustrated in Figure 4.4b, the same argument holds for TSO with a FIFO writer buffer
interposed between each core and the cache-coherent memory system. Thus, aside from the
write buffer, all the previous SC implementation discussion holds for TSO and provides a way
to build TSO implementations. Moreover, most current TSO implementations seem to use only
the above approach: take an SC implementation and insert write buffers.

```txt
  - switch -> cache coherent system -> SC -> write-buffer -> TSO
```

Regarding the write buffer, the literature and product space for how exactly speculative
cores implement them is beyond the scope of this chapter. For example, microarchitectures can
physically combine the store queue (uncommitted stores) and write buffer (committed stores),
and/or physically separate load and store queues.
Finally, multithreading introduces a subtle write buffer issue for TSO. TSO write buffers
are logically private to each thread context (virtual core). Thus, on a multithreaded core, one
thread context should never bypass from the write buffer of another thread context. This logical
separation can be implemented with per-thread-context write buffers or, more commonly, by
using a shared write buffer with entries tagged by thread-context identifiers that permit bypassing
only when tags match.

```txt
  - multithreading -> issue -> write-buffer -> private to each thread -> 2 threads on same core -> bypassing -> shared write-buffer -> entries tags

```

IMPLEMENTING ATOMIC INSTRUCTIONS
The implementation issues for atomic RMW instructions in TSO are similar to those for atomic
instructions for SC. The key difference is that TSO allows loads to pass (i.e., be ordered before)
earlier stores that have been written to a write buffer. The impact on RMWs is that the “write”
(i.e., store) may be written to the write buffer.

```txt
  load -> pass -> ordered before -> earlier store
```

To understand the implementation of atomic RMWs in TSO, we consider the RMW as
a load immediately followed by a store.
The load part of the RMW cannot pass earlier loads due to TSO’s ordering rules. It might
at first appear that the load part of the RMW could pass earlier stores in the write buffer, but this
is not legal. If the load part of the RMW passes an earlier store, then the store part of the RMW
would also have to pass the earlier store because the RMW is an atomic pair. But because stores
are not allowed to pass each other in TSO, the load part of the RMW cannot pass an earlier
store either.

```txt
atomic -> RMW -> load + store
-> load -> cannot pass earlier loads, and earlier stores
```

These ordering constraints on RMWs impact the implementation. Because the load part
of the RMW cannot be performed until earlier stores have been ordered (i.e., exited the write
buffer), the atomic RMW effectively drains the write buffer before it can perform the load part
of the RMW. Furthermore, to ensure that the store part can be ordered immediately after the
load part, the load part requires read-write coherence permissions, not just the read permissions
that suffice for normal loads. Lastly, to guarantee atomicity for the RMW, the cache controller
may not relinquish coherence permission to the block between the load and the store.

```txt
- RMW load -> earlier stores -> ordered -> exit buffer -> drains write buffer
- store right after load -> read-write coherence permissions
- atomic -> cache controller -> NOT handover permission to the block between load and store
```

More optimized implementations of RMWs are possible. For example, the write buffer
does not need to be drained as long as (a) every entry already in the write buffer has read-write
permission in the cache and maintains the read-write permission in the cache until the RMW
commits, and (b) the core performs MIPS R10000-style checking of load speculation (Section
3.8). Logically, all of the earlier stores and loads would then commit as a unit (sometimes
called a “chunk”) immediately before the RMW.

```txt
  - optimize -> write buffer -> entry -> read-write permission -> until RMW commit
    - load speculation -> checking -> MIPS R10000
    - all earlier stores and loads -> chunk -> commit as a unit before RMW
```

IMPLEMENTING FENCES
Systems that support TSO do not provide ordering between a store and a subsequent (in program
order) load, although they do require the load to get the value of the earlier store. In
situations in which the programmer wants those instructions to be ordered, the programmer
must explicitly specify that ordering by putting a FENCE instruction between the store and the
subsequent load.

```txt
  store/load -> FENCE -> order
```

The semantics of the FENCE specify that all instructions before the FENCE
in program order must be ordered before any instructions after the FENCE in program order.

```txt
FENCE -> split -> before FENCE after -> can't be reordered cross boundary
```

For systems that support TSO, the FENCE thus prohibits a load from bypassing an earlier
store. In Table 4.5, we revisit the example from Table 4.1, but we have added two FENCE
instructions that were not present earlier. Without these FENCEs, the two loads (L1 and L2)
can bypass the two stores (S1 and S2), leading to an execution in which r1 and r2 both get set
to zero. The added FENCEs prohibit that reordering and thus prohibit that execution.

```txt
  - example -> FENCE -> prohibit x=0 and y=0 (load isn't reordered before store)
```

Because TSO permits only one type of reordering, FENCEs are fairly infrequent and the
implementation of FENCE instructions is not too critical. A simple implementation—such as
draining the write buffer when a FENCE is executed and not permitting subsequent loads to
execute until an earlier FENCE has committed—may provide acceptable performance.
However, for consistency models that permit far more reordering (discussed in the next
chapter), FENCE instructions are more frequent and their implementations can have a significant
impact on performance.

```txt
  - TSO -> only store/load reordering -> FENCE -> not see much
    ->
```

Sidebar: Non-speculative TSO Optimizations
This sidebar describes some advanced non-speculative TSO optimizations.
Non-speculative TSO reordering. There have been papers that have shown that
both loads [11, 12] and stores [13] can be reordered non-speculatively, while still enforcing
TSO, using coherence delaying. As mentioned earlier, the key challenge is to ensure that
the delays do not cause cyclic dependencies that lead to a deadlock, which all of the above
papers address.

```txt
loads and stores -> reordered -> non-speculatively -> still TSO -> coherence delaying -> deadlock
```

RMW without write buffer drain. In Section 4.4.1, we showed how to move the
write buffer drain off the critical path using speculation. Rajaram et al. [10] show that the
same effect can be achieved non-speculatively if the atomicity semantics of an RMW are
redefined. Recall that for the RMW to be atomic, we earlier mandated that the read and
the write operations of the RMW must appear consecutively in the TSO global memory
order. Consider the following relaxation in which an RMW is deemed to be atomic as long
as writes to the same address as that of the RMW do not appear between the read and
write in the global memory order. Note that this relaxed definition matches the intuitive
definition of an RMW and is sufficient for them to be used in synchronization situations. At
the same time, it allows for an RMW implementation in which the load part of the RMW
can bypass the earlier stores in the write buffer without requiring MIPS R10000-style load
speculation checks. However, ensuring RMW atomicity necessitates coherence delaying
until the write buffer drains, which introduces a deadlock hazard. Rajaram et al. [10] show
how deadlocks can be avoided.

```txt
RMW -> no write buffer drain -> speculation -> non-sepculative
RMW -> atomic -> consecutive load+store -> memory order
relaxation -> writes to same address -> not appear between read and write -> global memory order -> intuitive -> sufficient
      -> load part -> bypass -> earlier stores -> no MIPS R10000 load speculation checks
        -> coherence delaying -> deadlock
```

Reordering past a FENCE. There have been several papers that have proposed optimized
FENCE implementations [3, 4, 6, 8] that enable memory operations following
the FENCE to be non-speculatively retired before those that precede the FENCE. These
techniques either use coherence delays or predecessor serialization or a combination of both.

```txt
FENCE -> reordering -> nospeculative retired before fence -> coherence delays -> predecessor serialization
```

COMPARING SC AND TSO
Now that we have seen two memory consistency models, we can compare them. How do SC,
TSO, etc., relate?
• Executions: SC executions are a proper subset of TSO executions; all SC executions are
TSO executions, while some TSO executions are SC executions and some are not. See
the Venn diagram in Figure 4.5a.
• Implementations: Implementations follow the same rules: SC implementations are a proper
subset of TSO implementations. See Figure 4.5b, which is the same as Figure 4.5a.
More generally, a memory consistency model Y is strictly more relaxed (weaker) than a
memory consistency model X if all X executions are also Y executions, but not vice versa. If Y
is more relaxed than X, then it follows that all X implementations are also Y implementations.
It is also possible that two memory consistency models are incomparable because both allow
executions precluded by the other.
As Figure 4.5 depicts, TSO is more relaxed than SC but less relaxed than incomparable
models MC1 and MC2. In the next chapter, we will see candidates for MC1 and MC2,
including a case study for the IBM Power memory consistency model.

```txt
SC -> TSO -> MC1/MC2
---> more relaxed
```

What is a Good Memory Consistency Model?
A good memory consistency model should possess Sarita Adve’s 3Ps [1] plus our fourth P:
• Programmability: A good model should make it (relatively) easy to write multithreaded
programs. The model should be intuitive to most users, even those who have not read the
details. It should be precise, so that experts can push the envelope of what is allowed.
• Performance: A good model should facilitate high-performance implementations at reasonable
power, cost, etc. It should give implementors broad latitude in options.
• Portability: A good model would be adopted widely or at least provide backward compatibility
or the ability to translate among models.
• Precision: A good model should be precisely defined, usually with mathematics. Natural
languages are too ambiguous to enable experts to push the envelope of what is allowed.

```txt
- good consistency model
  - programmability -> easy for multithreaded programs -> intuitive -> precise
  - performance -> high -> reasonable cost
  - portability -> widely adopted, backward compatability
  - precision: mathematics -> defined
```
