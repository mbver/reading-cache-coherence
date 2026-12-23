This chapter examines more relaxed (weak) memory consistency models that seek to preserve
only the orders that programmers “require.” The principal benefit of this approach is that mandating
fewer ordering constraints can facilitate higher performance by allowing more hardware
and software (compiler and runtime system) optimizations. The principal drawbacks are that
relaxed models must formalize when ordering is “required” and provide mechanisms for programmers
or low-level software to communicate such ordering to implementations, and vendors
have failed to agree on a single relaxed model, compromising portability.

```txt
more relaxed -> fewer ordering constraints -> higher performance -> more optimizations
  -> drawbacks -> define when ordering required -> implement ordering mechanism -> portability -> vendors failed to agree on 1 single relaxed model
```

A full exploration of relaxed consistency models is beyond the scope of this chapter.
This chapter is instead a primer that seeks to provide the basic intuition and help make the
reader aware of the limits of a simple understanding of these models. In particular, we provide
motivation for relaxed models (Section 5.1), present and formalize an example relaxed consistency
model XC (Section 5.2), discuss the implementation of XC, including atomic instructions
and instructions used to enforce ordering (Section 5.3), introduce sequential consistency for
data-race-free programs (Section 5.4), present additional relaxed model concepts (Section 5.5),
present the RISC-V and IBM Power memory model case studies (Section 5.6), point to further
reading and other commercial models (Section 5.7), compare models (Section 5.8), and touch
upon high-level-language memory models (Section 5.9).

```txt
motivation -> example -> formalize -> implementation -> atomic ->enforce ordering -> sequential consistency -> data-race
  -> additional concepts -> compare models
```

Consider the example depicted in Table 5.1. Most programmers would expect that r2 will always
get the value NEW because S1 is before S3 and S3 is before the dynamic instance of L1 that
loads the value SET, which is before L2. We can denote this:
• S1 ! S3 ! L1 loads SET ! L2.
Similarly, most programmers would expect that r3 will always get the value NEW because:
• S2 ! S3 ! L1 loads SET ! L3.
In addition to these two expected orders above, SC and TSO also require the orders S1!
S2 and L2!L3. Preserving these additional orders may limit implementation optimizations to

```txt
core 1: S1: data1 = new, S2: data2 = new, S3: flag = SET
core 2: L1: r1 = flag, if r1 = SET L2: x = data1, y = data2

programmers expected: S1 -> S3 -> L1 -> L2 and S2 -> S3 -> L1 -> L3
SC and TSO requires: S1 -> S2 and L2->L3 => not neded -> limit implementation optimizations
```

Table 5.2 depicts a more general case of the handoff between two critical sections using
the same lock. Assume that hardware supports lock acquire (e.g., with test-and-set doing a readmodify-
write and looping until it succeeds) and lock release (e.g., store the value 0). Let core
C1 acquire the lock, do critical section 1 with an arbitrary interleaving of loads (L1i) and stores
(S1j), and then release the lock. Similarly, let core C2 do critical section 2, including an arbitrary
interleaving of loads (L2i) and stores (S2j).
Proper operation of the handoff from critical section 1 to critical section 2 depends on the
order of these operations:
• All L1i, All S1j ! R1 ! A2 ! All L2i, All S2j,
where commas (“,”) separate operations whose order is not specified.
Proper operation does not depend on any ordering of the loads and stores within each
critical section—unless the operations are to the same address (in which case ordering is required
to maintain sequential processor ordering). That is:
• All L1i and S1j can be in any order with respect to each other, and
• All L2i and S2j can be in any order with respect to each other.
If proper operation does not depend on ordering among many loads and stores, perhaps
one could obtain higher performance by relaxing the order among them, since loads and stores
are typically much more frequent than lock acquires and releases. This is what relaxed or weak
models do.

```txt
core 1: A1 -> L1i, S1j -> R1 -> A2 -> L2i, S2j -> R2
- lock -> correct handoff -> NOT depends on ordering withing critical section, L1i, S1j can be reordered, similar to L2i, S2j
- for the same address -> must follow program order
- loads and stores -> much more frequent than lock acquires and releases
```

5.1.2 OPPORTUNITIES TO EXPLOIT REORDERING
Assume for now a relaxed memory consistency model that allows us to reorder any memory
operations unless there is a FENCE between them. This relaxed model forces the programmer
to reason about which operations need to be ordered, which is a drawback, but it also enables
many optimizations that can improve performance. We discuss a few common and important
optimizations, but a deep treatment of this topic is beyond the scope of this primer.

```txt
relaxed -> reorder -> any memory ops -> except FENCE
  -> need to think -> which ops need to be ordered
  -> enable more optimizations
```

Non-FIFO, Coalescing Write Buffer
Recall that TSO enables the use of a FIFO write buffer, which improves performance by hiding
some or all of the latency of committed stores. Although a FIFO write buffer improves
performance, an even more optimized design would use a non-FIFO write buffer that permits
coalescing of writes (i.e., two stores that are not consecutive in program order can write to the
same entry in the write buffer). However, a non-FIFO coalescing write buffer normally violates
TSO because TSO requires stores to appear in program order. Our example relaxed model allows
stores to coalesce in a non-FIFO write buffer, so long as the stores have not been separated
by a FENCE.

```txt
TSO -> FIFO write buffer -> more optimzed -> non-FIFO -> coalescing writes -> same entry -> non-consecutive -> violates TSO
-> relaxed model -> coalesce stores -> NOT separated by a FENCE
```

Simpler Support for Core Speculation
In systems with strong consistency models, a core may speculatively execute loads out of program
order before they are ready to be committed. Recall how the MIPS R10000 core, which
supports SC, used such speculation to gain better performance than a naive implementation that
did not speculate. The catch, however, is that speculative cores that support SC typically have
to include mechanisms to check whether the speculation is correct, even if mis-speculations are
rare [15, 21]. The R10000 checks speculation by comparing the addresses of evicted cache blocks
against a list of the addresses that the core has speculatively loaded but not yet committed (i.e.,
the contents of the core’s load queue). This mechanism adds to the cost and complexity of the
hardware, it consumes additional power, and it represents another finite resource that may constrain
instruction level parallelism. In a system with a relaxed memory consistency model, a core
can execute loads out of program order without having to compare the addresses of these loads
to the addresses of incoming coherence requests. These loads are not speculative with respect to
the relaxed consistency model (although they may be speculative with respect to, say, a branch
prediction or earlier stores by the same thread to the same address).

```txt
strong consistency -> speculatively loads -> out of program order -> before ready to be committed
  -> check -> mechanism -> R10000 -> evicted cache blocks vs list of speculated addresses -> cost + complexity
    -> consume additional power -> constrain parallelism
relaxed consistency -> loads out of program order -> without compare the addresses with coherent requests's
  -> speculative -> not to relaxed consistency model -> speculative to branch prediction and earlier stores -> same threads -> same addresses

  * for a load to the same address, the core might use write buffer and bypassing, so we don't have conflict
```

Coupling Consistency and Coherence
We previously advocated decoupling consistency and coherence to manage intellectual complexity.
Alternatively, relaxed models can provide better performance than strong models by
“opening the coherence box.” For example, an implementation might allow a subset of cores to
load the new value from a store even as the rest of the cores can still load the old value, temporarily
breaking coherence’s single-writer–multiple-reader invariant. This situation can occur,
for example, when two thread contexts logically share a per-core write buffer or when two cores
share an L1 data cache. However, “opening the coherence box” incurs considerable intellectual
and verification complexity, bringing to mind the Greek myth about Pandora’s box. As we will
discuss in Section 5.6.2, IBM Power permits the above optimizations. We will also explore in
Chapter 10 why and how GPUs and heterogeneous processors typically open the coherence box
while enforcing consistency. But first we explore relaxed models with the coherence box sealed
tightly.

```txt
  consistency model -> coherence -> relaxed some invariant -> SWMR -> better performance
    -> complexity -> IBM Power + GPUs + heterogenous processors
```

5.2 AN EXAMPLE RELAXED CONSISTENCY MODEL (XC)
For teaching purposes, this section introduces an eXample relaxed Consistency model (XC) that
captures the basic idea and some implementation potential of relaxed memory consistency models.
XC assumes that a global memory order exists, as is true for the strong models of SC and
TSO, as well as the largely defunct relaxed models for Alpha [33] and SPARC Relaxed Memory
Order (RMO) [34].

```
  relaxed consistency -> XC -> global memory order -> SC, TSO, Alpha, SPARC
```

5.2.1 THE BASIC IDEA OF THE XC MODEL
XC provides a FENCE instruction so that programmers can indicate when order is needed;
otherwise, by default, loads and stores are unordered. Other relaxed consistency models call
a FENCE a barrier, a memory barrier, a membar, or a sync. Let core Ci execute some loads
and/or stores, Xi, then a FENCE instruction, and then some more loads and/or stores, Yi. The
FENCE ensures that memory order will order all Xi operations before the FENCE, which
in turn is before all Yi operations. A FENCE instruction does not specify an address. Two
FENCEs by the same core also stay ordered. However, a FENCE does not affect the order of
memory operations at other cores (which is why “fence” may be a better name than “barrier”).
Some architectures include multiple FENCE instructions with different ordering properties;
for example, an architecture could include a FENCE instruction that enforces all orders except
from a store to a subsequent load. In this chapter, however, we consider only FENCEs that
order all types of operations.

```
FENCE -> else -> loads and stores -> unordered
FENCE -> barrier, sync ..
Core Ci -> loads and stores Xi -> FENCE -> loads and store Yi -> all Xi before Yi
  -> 2 FENCES -> ordered -> same core
FENCE -> not affect order of other cores -> barrier
```

XC’s memory order is guaranteed to respect (preserve) program order for:
• Load -> FENCE
• Store -> FENCE
• FENCE -> FENCE
• FENCE -> Load
• FENCE -> Store
XC maintains TSO rules for ordering two accesses to the same address only:
• Load -> Load to same address
• Load -> Store to the same address
• Store -> Store to the same address

These rules enforce the sequential processor model (i.e., sequential core semantics) and
prohibit behaviors that might astonish programmers. For example, the Store -> Store rule prevents
a critical section that performs “A = 1” then “A = 2” from completing strangely with A
set to 1. Likewise, the Load -> Load rule ensures that if B was initially 0 and another thread
performs “B = 1,” then the present thread cannot perform “r1 = B” then “r2 = B” with r1 getting
1 and r2 getting 0, as if B’s value went from new to old.

```txt
store -> store -> sequential core semantics -> A = 1, A = 2 -> prevent A = 1 finally
load -> load -> B = 0 -> (another thread) B = 1 -> r1 = B -> r2 = B -> prevent (1, 0)
```

XC ensures that loads immediately see updates due to their own stores (like TSO’s write
buffer bypassing). This rule preserves the sequentiality of single threads, also to avoid programmer
astonishment.

```txt
loads -> see updates -> by stores -> same thread
```

EXAMPLES USING FENCES UNDER XC
Table 5.3 shows how programmers or low-level software should insert FENCEs in the program
of Table 5.1 so that it operates correctly under XC. These FENCEs ensure:
• S1, S2 ! F1 ! S3 ! L1 loads SET ! F2 ! L2, L3.
The F1 FENCE, which orders stores, makes sense to most readers, but some are surprised
by the need for the F2 FENCE ordering loads. However, if one allows the loads to execute out of
order, they can make it look like in-order stores executed out of order. For example, if execution
can proceed as L2, S1, S2, S3, L1, and L3, then L2 can obtain the value 0. This result is especially
possible for a program that does not include the B1 control dependence, so that L1 and L2 are
consecutive loads to different addresses, wherein reordering seems reasonable, but is not.

```txt
Program order → possible hardware reordering → unexpected memory observation → need for F2 FENCE.
```

More formally, an XC execution requires the following.

---

1. All cores insert their loads, stores, and FENCEs into the order <m respecting:
   • If L(a) <p FENCE) => L(a) <m FENCE /* Load -> FENCE _/
   • If S(a) <p FENCE) => S(a) <m FENCE /_ Store -> FENCE _/
   • If FENCE <p FENCE => FENCE <m FENCE /_ FENCE -> FENCE _/
   • If FENCE <p L(a)) => FENCE <m L(a) /_ FENCE ! Load _/
   • If FENCE <p S(a)) => FENCE <m S(a) /_ FENCE ! Store */
2. All cores insert their loads and stores to the same address into the order <m respecting:
   • If L(a) <p L’(a) => L(a) <m L’ (a) /* Load ! Load to same address _/
   • If L(a) <p S(a) => L(a) <m S(a) /_ Load ! Store to same address _/
   • If S(a) <p S’(a)) => S(a) <m S’ (a) /_ Store ! Store to same address */
3. Every load gets its value from the last store before it to the same address:
   Value of L(a) = Value of MAX <m {S(a) | S(a) <m L(a) or S(a) <p L(a)} /* Like TSO */

---

With the formalisms of the last section, we can now reveal why Section 5.2.2’s two examples
work correctly. Figure 5.1a shows an XC execution of the example from Table 5.3 in which
core C1’s stores S1 and S2 are reordered, as are core C2’s loads L2 and L3. Neither reordering,
however, affects the results of the program. Thus, as far as the programmer can tell, this XC
execution is equivalent to the SC execution depicted in Figure 5.1b, in which the two pairs of
operations are not reordered.
Similarly, Figure 5.2a depicts an execution of the critical section example from Table 5.4
in which core C1’s loads L1i and stores S1j are reordered with respect to each other, as are core
C2’s L2i and stores S2j. Once again, these reorderings do not affect the results of the program.
Thus, as far as the programmer can tell, this XC execution is equivalent to the SC execution
depicted in Figure 5.2b, in which no loads or stores are reordered.
These examples demonstrate that, with sufficient FENCEs, a relaxed model like XC can
appear to programmers as SC. Section 5.4 discusses generalizing from these examples, but first
let us implement XC.

```txt
XC -> re-order Si, Sj and Li, Lj -> with FENCE -> appear as SC
```

5.3 IMPLEMENTING XC
This section discusses implementing XC. We follow an approach similar to that used for implementing
SC and TSO in the previous two chapters, in which we separate the reordering of core
operations from cache coherence. Recall that each core in a TSO system was separated from
shared memory by a FIFO write buffer. For XC, each core will be separated from memory by a
more general reorder unit that can reorder both loads and stores.
As depicted by Figure 5.3a, XC operates as follows.
• Loads, stores, and FENCEs leave each core Ci in Ci’s program order <p and enter the tail
of Ci’s reorder unit.
• Ci’s reorder unit queues operations and passes them from its tail to its head, either in
program order or reordered within by rules specified below. A FENCE gets discarded
when it reaches the reorder unit’s head.
• When the switch selects core Ci, it performs the load or store at the head of Ci’s reorder
unit.

```txt
XC -> reorder unit instead of write buffer -> reorder load/store with fences -> discard fence before going out
```

The reorder units obey rules for (1) FENCEs, (2) operations to the same address, and
(3) bypassing.

1. FENCEs can be implemented in several different ways (see Section 5.3.2), but they must
   enforce order. Specifically, regardless of address, the reorder unit may not reorder:
   Load ! FENCE, Store ! FENCE, FENCE ! FENCE, FENCE ! Load, or
   FENCE ! Store
2. For the same address, the reorder unit may not reorder:
   Load ! Load, Load ! Store, Store ! Store (to the same address)
3. The reorder unit must ensure that loads immediately see updates due to their own stores.

Not surprisingly, all of these rules mirror those of Section 5.2.3.
In the previous two chapters, we argued that the switch and memory in SC and TSO
implementations could be replaced by a cache-coherent memory system. The same argument
holds for XC, as illustrated by Figure 5.3b. Thus, as for SC and TSO, an XC implementation
can separate core (re)ordering rules from the implementation of cache coherence. As before,
cache coherence implements the global memory order. What is new is that memory order can
more often disrespect program order due to reorder unit reorderings.

```txt
SC, TSO -> switch and memory -> cache coherent system -> same for XC -> separate core's ordering and cache coherent system
cache coherent -> global memory order -> disrespect program order -> unit reorderings
```

In the late 1990s, one of us saw the trend toward speculative cores as diminishing the raison
d’être for relaxed models (better performance) and argued for a return to the simpler interfaces
of SC or TSO [22]. Although we still believe that simple interfaces are good, the move did not
happen. One reason is corporate momentum. Another reason is that not all future cores will
be highly speculative due to power-limited deployments in embedded chips and/or chips with
many (asymmetric) cores.

```txt
speculation -> more power -> more complex -> low power chips, embedded, hybrid ...
```

ATOMIC INSTRUCTIONS WITH XC
There are several viable ways of implementing an atomic RMW instruction in a system that
supports XC. The implementation of RMWs also depends on how the system implements XC;
in this section, we assume that the XC system consists of dynamically scheduled cores, each of
which is connected to the memory system by a non-FIFO coalescing write buffer.

```txt
non-FIFO coalescing buffer
```

In this XC system model, a simple and viable solution would be to borrow the implementation
we used for TSO. Before executing an atomic instruction, the core drains the write
buffer, obtains the block with read-write coherence permissions, and then performs the load part
and the store part. Because the block is in a read-write state, the store part performs directly to
the cache, bypassing the write buffer. Between when the load part performs and the store part
performs, if such a window exists, the cache controller must not evict the block; if an incoming
coherence request arrives, it must be deferred until the store part of the RMW performs.

```txt
- we are borrowing TSO technique on a NON-FIFO write buffer
borrowing TSO -> drain write buffer -> block with read-write permissions -> perform load part and store part
read-write state -> write to cache directly -> bypass write buffer
between load and store -> window -> not evict block -> incoming request -> deferred -> until RMW store finishes
```

Borrowing the TSO solution for implementing RMWs is simple, but it is overly conservative
and sacrifices some performance. Notably, draining the write buffer is not required because
XC allows both the load part and the store part of the RMW to pass earlier stores. Thus, it is
sufficient to simply obtain read-write coherence permissions to the block and then perform the
load part and the store part without relinquishing the block between those two operations.

```txt
borrowing TSO -> sacrifice performance -> draining buffer -> not require
non-fifo buffer -> reordering -> different addressses -> it doesn't matter
for the same address -> follow program order
```

Other implementations of atomic RMWs are possible, but they are beyond the scope
of this primer. One important difference between XC and TSO is how atomic RMWs are
used to achieve synchronization. In Table 5.6, we depict a typical critical section, including
lock acquire and lock release, for both TSO and XC. With TSO, the atomic RMW is used to
attempt to acquire the lock, and a store is used to release the lock. With XC, the situation is
more complicated. For the acquire, XC does not, by default, constrain the RMW from being
reordered with respect to the operations in the critical section. To avoid this situation, a lock
acquire must be followed by a FENCE. Similarly, the lock release is not, by default, constrained
from being reordered with respect to the operations before it in the critical section. To avoid
this situation, a lock release must be preceded by a FENCE.

```txt
- XC, TSO -> acquire/release is achieved naturally. we don't care about re-ordering of store on the flag and later loads on other addresses
- for XC -> acquire needs FENCE before entering critical section. we don't want the loads and stores below reordered before we can observe the lock. for release, we need FENCE before setting the lock. we don't want the loads and stores in critical section reordered after the lock, that is they are executing without the lock held!
```

===> this lock acquire/release flow is exactly the same as compare_exchange in Rust? so compare_exchange is used to implement lock?
---> NO, the leading fence and trailing fence semantics if reverse: first is Release, the second is Acquire, that's weird! -> It's normal, nothing weird. we don't want to top to mess up with our store and we don't want the bottom to mess up with our return result

- parking_lot use relaxed ordering? -> it doesn't release at the end

```rs
    fn lock_exclusive(&self) -> Self::ExclusiveGuard {
        if self
            .state
            .compare_exchange_weak(0, WRITER_BIT, Ordering::Acquire, Ordering::Relaxed)
            .is_ok()
        {
            self.deadlock_acquire_all();
            Self::ExclusiveGuard::new()
        } else {
            self.lock_exclusive_slow(None).unwrap()
        }
    }
```

5.3.2 FENCES WITH XC
If a core C1 executes some memory operations Xi, then a FENCE, and then memory operations
Yi, the XC implementation must preserve order. Specifically, the XC implementation must order
Xi <m FENCE <m Yi. We see three basic approaches:

• An implementation can implement SC and treat all FENCEs as no-ops. This is not done
(yet) in a commercial product, but there have been academic proposals, e.g., via implicit
transactional memory [16].
• An implementation can wait for all memory operations Xi to perform, consider the
FENCE done, and then begin memory operations Yi. This “FENCE as drain” method is
common, but it makes FENCEs costly.
• An implementation can aggressively push toward what is necessary, enforcing Xi <m
FENCE <m Yi, without draining. Exactly how one would do this is beyond the scope
of this primer. While this approach may be more complex to design and verify, it can lead
to better performance than draining.

```txt
- ways to implement FENCE
  - drain: wait all memory ops of Xi and FENCE is no-ops -> costly
  - no-drain -> performance -> complex
```

In all cases, a FENCE implementation must know when each operation Xi is done (or
at least ordered). Knowing when an operation is done can be especially tricky for a store that
bypasses the usual cache coherence (e.g., a store to an I/O device or one using some fancy write
update optimization).

```txt
FENCE -> know when each operation is done -> tricky -> bypass cache coherence
store to I/O device will go directly to it, not through cache and memory
```

5.3.3 A CAVEAT
Finally, an XC implementor might say, “I’m implementing a relaxed model, so anything goes.”
This is not true. One must obey the many XC rules, e.g., Load!Load order to the same address
(this particular ordering is actually non-trivial to enforce in an out-of-order core). Moreover, all
XC implementations must be strong enough to provide SC for programs that have FENCEs
between each pair of instructions because these FENCEs require memory order to respect all
of the program order.

```txt
XC rules -> NOT anything goes -> same address -> load-load order -> FENCE -> SC
```

Children and computer architects would like “to have their cake and eat it too.” For memory
consistency models, this can mean enabling programmers to reason with the (relatively) intuitive
model of SC while still achieving the performance benefits of executing on a relaxed model like
XC.
Fortunately, simultaneously achieving both goals is possible for the important class of
data-race-free (DRF) programs [3]. Informally, a data race occurs when two threads access the
same memory location, at least one of the accesses is a write, and there are no intervening synchronization
operations. Data races are often, but not always, the result of programming errors
and many programmers seek to write DRF programs. SC for DRF programming asks programmers
to ensure programs are DRF under SC by writing correctly synchronized programs and
labeling the synchronization operations; it then asks implementors to ensure that all executions
of DRF programs on the relaxed model are also SC executions by mapping the labeled synchronization
operations to FENCEs and RMWs supported by the relaxed memory model. XC and
most commercial relaxed memory models have the necessary FENCE instructions and RMWs
to recover SC. Moreover, this approach also serves as a foundation for Java and CCC high-level
language (HLL) memory models (Section 5.9).

```txt
DRF: data race free -> SC code -> proper synchronization -> XC -> insert FENCE and RMW -> work the same with SC
```

A more concrete understanding of “SC for DRF” requires some definitions.
• Some memory operations are tagged as synchronization (“synchronization operations”),
while the rest are tagged data by default (“data operations”). Synchronization operations
include lock acquires and releases.

```txt
synchronization ops vs data ops
```

• Two data operations Di and Dj conflict if they are from different cores (threads) (i.e., not
ordered by program order), access the same memory location, and at least one is a store.

```txt
data ops conflict -> same memory address -> same time -> different core -> one is a store
```

• Two synchronization operations Si and Sj conflict if they are from different cores (threads),
access the same memory location (e.g., the same lock), and at least one of the synchronization
operations is a write (e.g., acquire and release of a spinlock conflict, whereas two
read_locks on a reader-writer lock do not).

```txt
synchronization conflict -> different cores -> same lock -> one is write
```

• Two synchronization operations Si and Sj transitively conflict if either Si and Sj conflict or
if Si conflicts with some synchronization operation Sk, Sk <p Sk’ (i.e., Sk is earlier than
Sk’ in a core K’s program order), and Sk’ transitively conflicts with Sj.

```txt
transitively conflict might happen on different addresses
Core 0:              Core 1:
  Sk: write X          Si: read X
  |
  | program order
  v
  Sk': write Y         Sj: read Y
```

• Two data operations Di and Dj race if they conflict and they appear in the global memory
order without an intervening pair of transitively conflicting synchronization operations
by the same cores (threads) i and j. In other words, a pair of conflicting data operations
Di <m Dj are not a data race if and only if there exists a pair of transitively conflicting
synchronization operations Si and Sj such that Di <m Si <m Sj <m Dj.

```txt
- the condition Sk <p Sk' is not enough. it must be enforced with Sk <m Sk' via FENCE
Di <m Si <m Sk <m Sk' <m Sj <m Dj
```

• An SC execution is data-race-free (DRF) if no data operations race.
• A program is DRF if all its SC executions are DRF.
• A memory consistency model supports “SC for DRF programs” if all executions of all
DRF programs are SC executions. This support usually requires some special actions for
synchronization operations.

```rs
// data: plain memory; a, b: AtomicBool

// Parser
data = parse();
a.store(true, Release);

// Forwarder: never touches data
while !a.load(Acquire) {}
b.store(true, Release);

// Consumer: never touches `a`
while !b.load(Acquire) {}
use_it(data);
```

- this example is contrived, we can run them sequentially on a thread

```rs
// Parser
data = parse();
a.store(true, Release);

// Indexer
while !a.load(Acquire) {}
index = build_index(&data);
b.store(true, Release);

// Consumer
while !b.load(Acquire) {}
search(&data, &index);
```

We recommend the latter “sequential consistency for data-race-free” approach almost always,
leaving the former approach only to experts writing code like synchronization libraries or
device drivers

5.5.1 RELEASE CONSISTENCY
In the same ISCA 1990 session in which Adve and Hill proposed “SC for DRF,” Gharachorloo
et al. [20] proposed release consistency (RC). Using the terminology of this chapter, the key observation
of RC is that surrounding all synchronization operations with FENCEs is overkill. With
a deeper understanding of synchronization, a synchronization acquire needs only a succeeding
FENCE, while a synchronization release needs only a preceding FENCE.

5.6.1 RISC-V WEAK MEMORY ORDER (RVWMO)
RISC-V implements a memory model, RVWMO,1 which can be understood as a mix of Release
Consistency (RC) and XC. Similarly to XC, RVWMO is defined in terms of a global
memory order (a total order of all memory operations) and has several variants of FENCE
instructions. Similarly to RC, loads and stores can carry annotations: a load instruction can
carry an ACQUIRE annotation, a store instruction can carry a RELEASE annotation, and an
RMW instruction can be annotated with a RELEASE, ACQUIRE, or both RELEASE and
ACQUIRE. In the following, we will provide a summary of the RVWMO memory model, explaining
how RVWMO combines aspects of XC and RC. We will also discuss how RVWMO
is subtly stronger than XC in some aspects while being weaker in other aspects.
RELEASE/ACQUIRE orderings. There are two types of ACQUIRE annotations:
ACQUIRE-RCPC and ACQUIRE-RCSC .2 Likewise, there are two types of RELEASE annotations:
RELEASE-RCPC and RELEASE-RCSC . Whereas a load (store) can carry either
of the ACQUIRE (RELEASE) annotations, an RMW can carry only RCSC annotations. The
annotations preserve the following orderings:
• ACQUIRE ! Load,Store (ACQUIRE refers to both ACQUIRE-RCSC and
ACQUIRE-RCPC )
• Load,Store ! RELEASE (RELEASE refers to both RELEASE-RCSC and
RELEASE-RCPC )
• RELEASE-RCSC ! ACQUIRE-RCSC
FENCE orderings. RVWMO has several variants of FENCE instructions. There is a strong
FENCE instruction, FENCE RW,RW,3 which, like the one in XC, enforces the Load,Store
! Load,Store orderings. In addition, there are five other non-trivial combinations: FENCE
RW, W; FENCE R,RW; FENCE R,R; FENCE W,W; and FENCE.TSO. FENCE R,R, for
instance, enforces the Load!Load orderings only. FENCE.TSO enforces the Load!Load,
Store ! Store and the Load ! Store orderings but not Store ! Load.

```txt
FENCE prevent the upper and the lower from mixing up
But for weaker fence, like FENCE.TSO, store -> fence -> load can be reordered to load -> fence -> store
similarly, FENCE R,R do not prevent W from crossing boundary
```

Consider the example shown in Table 5.13, also referred to as load buffering. Let us assume
that both x and y are initially 0. Can both r1 and r2 be allowed to read an arbitrary value (say
42), out of thin air? Somewhat surprisingly, XC does not prohibit this behavior. Because there is
no FENCE between either L1 and S1 nor L2 and S2, XC does not enforce either of the Load
! Store orderings. This can cause an execution in which:
• S1 predicts that L1 will read 42 and then speculatively writes 42 to y,
• L2 reads 42 from y into r2,
• S2 writes 42 to x, and
• L1 reads 42 from x into r1, thereby making the initial prediction “correct.”

RVWMO, however, disallows this behavior by implicitly mandating both Load!Store orderings
(L1 ! S1 and L2 ! S2) since there is a data dependency between each of the loads and
the stores: the value read by each of the loads is written by the following store.

```txt
RVWMO prevent reading a value out of thin air
```

Same address orderings. Recall that XC maintains TSO ordering rules for accesses to the same
address. Like XC, RVWMO also enforces Load!Store, Store!Store orderings and does not
enforce Store!Load orderings to the same address. Differently from XC, RVWMO does not
enforce Load!Load ordering to the same address in all situations. It is only enforced when: (a)
there is no store to the same address between the two loads and (b) the two loads return values
written by different stores. For a detailed discussion on the rationale for this subtlety, readers are
referred to the RISC-V specification [31].

```txt
no load-load ordering? -> only when there is a store to the same address in between or values are changed by different stores
```

5. RELAXED MEMORY CONSISTENCY
   RMWs. RISC-V supports two types of RMWs: atomic memory operations (AMO) and load
   reserved/store conditionals (LdR/StC). Whereas AMOs come from a single instruction (e.g.,
   fetch-and-increment), LdR/StCs are actually composed of two separate instructions: the LdR
   which brings in a value and a reservation to the core and StC which succeeds only if the reservation
   is still held. The atomicity semantics of the two types of RMWs are subtly different.
   Similarly to an XC RMW, an AMO is said to be atomic if the load and store appear consecutively
   in the global memory order. LdR/StC is weaker. Suppose the LdR reads a value produced
   by store s; an LdR/StC is said to be atomic as long as there are no stores to the same address
   between s and the StC in the global memory order.

```txt
  LdR/StC is exactly what we use in atomic expansion of compare exchange -> it is weaker
```

---

First, stores in Power are performed with respect to (w.r.t.) other cores, not w.r.t. memory.
A store by core C1 is “performed w.r.t.” core C2 when any loads by core C2 to the same address
will see the newly stored value or a value from a later store, but not the previous value that was
clobbered by the store. Power ensures that if core C1 uses FENCEs to order store S1 before
S2 and before S3, then the three stores will be performed w.r.t. every other core Ci in the same
order. In the absence of FENCEs, however, core C1’s store S1 may be performed w.r.t. core C2
but not yet performed w.r.t. to C3. Thus, Power is not guaranteed to create a total memory order
(<m) as did XC.

```txt
stores -> w.r.t other cores -> no global memory order
```
