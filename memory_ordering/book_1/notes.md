```rs
match (*raw.header).state.compare_exchange_weak(
    state,
    state | SCHEDULED,
    Ordering::AcqRel,
    Ordering::Acquire,
) {
    Ok(_) => {
        // If the task is not yet scheduled and isn't currently running, now is the
        // time to schedule it.
        if state & RUNNING == 0 {
            // Schedule the task.
            Self::schedule(ptr);
        } else {
            // Drop the waker.
            Self::drop_waker(ptr);
        }

        break;
    }
    Err(s) => state = s,
}
```

- the doc is misleading. the failure path is not independent from the success path
  - the load depends on 1st ordering, in this case Acquire
  - when it fails, it will decide whether to publish its result or not
    - it means all the load and stores before it in the current thread
    - normally, we don't publish when failed, so Relaxed ordering is more correct
