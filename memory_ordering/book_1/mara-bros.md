- this is very distracting.

```txt
The different memory ordering options have a strict formal definition to make sure we know exactly what we’re allowed to assume, and for compiler writers to know exactly what guarantees they need to provide to us. To decouple this from the details of specific processor architectures, memory ordering is defined in terms of an abstract memory model.

Rust’s memory model, which is mostly copied from C++, doesn’t match any existing processor architecture, but instead is an abstract model with a strict set of rules that attempt to represent the greatest common denominator of all current and future architectures, while also giving the compiler enough freedom to make useful assumptions while analyzing and optimizing programs.

We’ve already seen a part of the memory model in action in "Borrowing and Data Races" in Chapter 1, where we talked about how data races result in undefined behavior. Rust’s memory model allows for concurrent atomic stores, but considers concurrent non-atomic stores to the same variable to be a data race, resulting in undefined behavior.

On most processor architectures, however, there is actually no difference between an atomic store and a regular non-atomic store, as we’ll see in Chapter 7. One could argue that the memory model is more restrictive than necessary, but these strict rules make it easier to reason about a program, both for the compiler and the programmer, and they leave space for future developments.
```

- replace it with

```
Memory ordering is part of Rust's memory model, which is mostly based on C++.

The memory model defines rules for how concurrent operations can access shared memory and what results are allowed. Programmers use these rules to reason about concurrent programs and avoid data races and undefined behavior.

Memory ordering specifies the guarantees provided by atomic operations. The compiler and hardware must preserve these guarantees when executing the program.

```

```
Memory ordering is part of Rust's memory model, which is mostly based on C++.

It defines the guarantees provided by atomic operations when multiple threads access shared memory. These guarantees help programmers reason about concurrent code and determine which memory operations can safely be reordered.

The compiler and hardware must preserve these guarantees when executing the program.
```

- replace this

```
The memory model defines the order in which operations happen in terms of happens-before relationships. This means that as an abstract model, it doesn’t talk about machine instructions, caches, buffers, timing, instruction reordering, compiler optimizations, and so on, but instead only defines situations where one thing is guaranteed to happen before another thing, and leaves the order of everything else undefined.
```

```
A happens-before B means that if another thread can observe B, it is also guaranteed to observe the effects of A.
```

- replace this

```
The basic happens-before rule is that everything that happens within the same thread happens in order. If a thread is executing f(); g();, then f() happens-before g().

Between threads, however, happens-before relationships only occur in a few specific cases, such as when spawning and joining a thread, unlocking and locking a mutex, and through atomic operations that use non-relaxed memory ordering. Relaxed memory ordering is the most basic (and most performant) memory ordering that, by itself, never results in any cross-thread happens-before relationships.
```

```
Relaxed is the weakest memory ordering for atomic operations. It guarantees atomicity but does not establish happens-before relationships between threads.
```

- replace this

```
To explore what that means, let’s take a look at the following example where we assume a and b are concurrently executed by different threads:

static X: AtomicI32 = AtomicI32::new(0);
static Y: AtomicI32 = AtomicI32::new(0);

fn a() {
    X.store(10, Relaxed); 1
    Y.store(20, Relaxed); 2
}

fn b() {
    let y = Y.load(Relaxed); 3
    let x = X.load(Relaxed); 4
    println!("{x} {y}");
}
```

```rs
use std::sync::atomic::{AtomicI32, Ordering::Relaxed};
use std::thread;

static X: AtomicI32 = AtomicI32::new(0);
static Y: AtomicI32 = AtomicI32::new(0);

fn main() {
    let a = thread::spawn(|| {
        X.store(10, Relaxed);
        Y.store(20, Relaxed);
    });

    let b = thread::spawn(|| {
        let y = Y.load(Relaxed);
        let x = X.load(Relaxed);
        println!("{x} {y}");
    });

    a.join().unwrap();
    b.join().unwrap();
}
```

- replace this

```
If either of a or b completes before the other starts, the output will be 0 0 or 10 20. If a and b run concurrently, it’s easy to see how the output can be 10 0. One way this can happen is if the operations run in this order: 3 1 2 4.

More interestingly, the output can also be 0 20, even though there is no possible globally consistent order of the four operations that would result in this outcome. When 3 is executed, there is no happens-before relationship with 2, which means it could load either 0 or 20. When 4 is executed, there is no happens-before relationship with 1, which means it could load either 0 or 10. Given this, the output 0 20 is a valid outcome.

The important and counter-intuitive thing to understand is that operation 3 loading the value 20 does not result in a happens-before relationship with 2, even though that value is the one stored by 2. Our intuitive understanding of the concept of "before" breaks down when things don’t necessarily happen in a globally consistent order, such as when instruction reordering is involved.

A more practical and intuitive, but less formal, understanding is that from the perspective of the thread executing b, operations 1 and 2 might appear to happen in the opposite order.
```

```md
Possible outputs
Output (x, y) Explanation
(0, 0) Thread B reads both values before Thread A stores them.
(10, 20) Thread A stores both values before Thread B reads them.
(10, 0) Thread B reads X after its store, but reads Y before its store.
(0, 20) Thread B reads Y after its store, but reads X before its store.

(0, 20) because thread 1 observe the order of writes differently.
```

----> more on weak consistency hardware. why every core can have a differnt view? There is no global memory order?

- replace this

```
While atomic operations using relaxed memory ordering do not provide any happens-before relationship, they do guarantee a total modification order of each individual atomic variable. This means that all modifications of the same atomic variable happen in an order that is the same from the perspective of every single thread.
```

```

`Relaxed` ordering does not impose additional ordering constraints on memory operations. The compiler and processor can reorder operations as long as they preserve the guarantees required by the memory model.

However, every atomic variable still has a single modification order that all threads must respect. This guarantee is maintained by the memory model and implemented by the hardware's cache coherence mechanisms.

```

```

```
