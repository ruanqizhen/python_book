# Multiprocessing

## Creating Processes

Similar to threads, Python provides the `multiprocessing` standard library module to create and manage processes, offering a rich API to implement multi-process applications.

Here is an example of creating a new process:

```python
from multiprocessing import Process

def worker_function(number):
    print(f"Process {number} is working.")

if __name__ == "__main__":
    p = Process(target=worker_function, args=(1,))
    p.start()
    p.join()
    
```

In this code, `worker_function` accepts a `number` argument and runs in a separate child process. The line `p = Process(target=worker_function, args=(1,))` instantiates a process object, setting its target function to `worker_function` and passing `(1,)` as arguments. Calling `p.start()` spawns the child process and begins execution, while `p.join()` blocks the parent main process until the child process finishes execution.

### Start Methods and the __main__ Guard

How a child process is created matters. Python has three start methods:

- **fork**: copies the parent process's memory; the child starts with all of the parent's state. Unix only, formerly the Linux default. If the parent has multiple threads, only the forking thread survives in the child, and lock states can be inconsistent — a source of subtle bugs.
- **spawn**: starts a fresh Python interpreter, re-imports the main module, then runs the target function. The default on Windows and macOS.
- **forkserver**: starts a clean server process first, then forks each child from it — avoiding the multithreaded-fork problems while starting faster than spawn. Since Python 3.14 it is the default on Unix (except macOS).

Spawn and forkserver share a consequence: the child re-imports the main module. If process-creation code sits at module top level unguarded, importing it in the child runs it again, creating yet more processes — at best a `RuntimeError` about bootstrapping, at worst recursive explosion. That is why every example in this chapter puts startup code under `if __name__ == "__main__":`. This is the first rule of multiprocessing, and it is non-negotiable on Windows.

A second consequence is how data travels: the target function and its arguments are pickled and sent to the child. Hence:

- the target must be a module-level function — lambdas, closures, and nested functions cannot be targets, because pickle cannot find them;
- arguments and return values must be picklable — file handles, locks, and database connections cannot cross;
- under spawn/forkserver the child does not inherit the parent's memory state; globals it sees are the freshly imported initial values. Do not pass data through globals; use the pipes and queues below.


## Process Pool

Spawning and context-switching processes incurs higher operating system overhead than working with threads. Because systems have a limited number of physical CPU cores, creating more processes than there are cores does not improve performance; instead, it slows down execution due to CPU context-switching overhead. To maximize parallel efficiency, you should rate-limit active processes. Rather than launching a new process for every task, use a **Process Pool** to maintain a fixed number of worker processes.

### Creating a Pool

When initializing a process pool, you can specify the number of worker processes to maintain. If omitted, the default comes from `os.process_cpu_count()` (Python 3.13+), which reports the CPUs actually available to this process, taking container (Docker/Kubernetes) CPU quotas and affinity into account rather than simply counting the machine's cores. In a container this matters: on a 72-core machine where your quota is 4 cores, spawning 72 processes only makes them fight each other.

```python
from multiprocessing import Pool
pool = Pool(processes=4)  # Create a process pool with 4 processes
```

### Distributing Tasks

The most common way to distribute work is using the pool's `map` or `map_async` methods. These are asynchronous equivalents of the built-in [map()](high_order#map) function, executing tasks in parallel across the workers:

```python
def square(x):
    return x * x

results = pool.map(square, [1, 2, 3, 4])  # Output: [1, 4, 9, 16]
```

The pool.map() method in the program above executes the square() function in parallel across multiple processes.

For individual tasks, use `apply` (blocking) or `apply_async` (non-blocking, returning an `AsyncResult` object):

```python
# After submitting the task, the main process can continue doing other things without being blocked
async_result = pool.apply_async(func, args=(arg1, arg2))

print("Task submitted, running in the background...")

# When the result is needed, call get(). If the task is not complete, this will block
result = async_result.get()
```

### Closing

After submitting all tasks, close the pool to prevent new submissions and clean up resources:

```python
pool.close()
pool.join()  # Wait for all processes to complete
```

Alternatively, calling `terminate()` immediately stops all worker processes, aborting any active tasks.

In a process pool, each process runs in its own isolated memory space. They do not share variables or memory state, avoiding the synchronization bugs common in multithreaded code. If a worker process raises an exception, that error is propagated back to the main process when retrieving the results; therefore, you should always handle exceptions when working with a process pool.


### The Modern Entry Point: ProcessPoolExecutor

As with thread pools, the entry point used in real projects is usually `concurrent.futures.ProcessPoolExecutor`. Its interface is identical to `ThreadPoolExecutor` — swap the class name to switch between threads, processes, and subinterpreters — and task exceptions come back through `Future.result()`:

```python
from concurrent.futures import ProcessPoolExecutor

def square(x):
    return x * x

if __name__ == "__main__":
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(square, [1, 2, 3, 4])))   # Output: [1, 4, 9, 16]
```

Prefer `ProcessPoolExecutor` in new code; `multiprocessing.Pool` still works and is worth knowing for reading older code.

## Data Communication

Because each process has an isolated memory space, processes cannot share variables directly. To pass data between processes, use the communication utilities provided by the `multiprocessing` module.

### Pipe

A **pipe** (`Pipe`) establishes a communication channel between two processes, which can be unidirectional or bidirectional:

```python
from multiprocessing import Process, Pipe

def worker(conn):
    conn.send("Data sent by the worker process")
    conn.close()

if __name__ == "__main__":
    parent_conn, child_conn = Pipe()
    p = Process(target=worker, args=(child_conn,))
    p.start()
    print(parent_conn.recv())  # Output: "Data sent by the worker process"
    p.join()
```

`Pipe()` returns a tuple containing two connection objects representing the two endpoints of the pipe. In this code, the parent process uses `parent_conn` to read data, while the child process writes to `child_conn`.

### Queue

While pipes are easy to use, they are limited to one-to-one communication. For more complex architectures with multiple reader or writer processes, you should use a queue.

A multi-process safe **queue** (`Queue`) coordinates data exchange, allowing multiple processes to push and pop items concurrently:

```python
from multiprocessing import Process, Queue

def worker(q):
    q.put("Data sent by the worker process")

if __name__ == "__main__":
    q = Queue()
    p = Process(target=worker, args=(q,))
    p.start()
    print(q.get())  # Output: "Data sent by the worker process"
    p.join()
```

Queues are ideal for producer-consumer architectures. For example, some processes can read telemetry from hardware interfaces and push it to a queue, while consumer processes pull from the queue to plot charts or write logs.

### Value and Array

To share individual primitives or arrays directly in shared memory, use `Value` or `Array`:

```python
from multiprocessing import Process, Value, Array

def worker(val, arr):
    val.value = 100
    for i in range(len(arr)):
        arr[i] = -arr[i]

if __name__ == "__main__":
    val = Value('i', 0)                # 'i' represents integer
    arr = Array('d', [1.0, 2.0, 3.0])  # 'd' represents double-precision float
    p = Process(target=worker, args=(val, arr))
    p.start()
    p.join()
    print(val.value)   # Output: 100
    print(arr[:])      # Output: [-1.0, -2.0, -3.0]
```

### Manager

A **manager** (`Manager`) runs a server process that manages Python objects (like lists or dictionaries) and allows other processes to manipulate them via proxy objects:

```python
from multiprocessing import Process, Manager

def worker(l, d):
    l[1] = 100
    d["b"] = "Updated"

if __name__ == "__main__":
    with Manager() as manager:
        l = manager.list([1, 2, 3])
        d = manager.dict({"a": "Initial", "b": "Original"})

        p = Process(target=worker, args=(l, d))
        p.start()
        p.join()

        print(l)  # Output: [1, 100, 3]
        print(d)  # Output: {'a': 'Initial', 'b': 'Updated'}
```

Note that using shared objects like `Value` or `Array` can still lead to race conditions. To guarantee consistency when mutating shared memory, protect the operations using lock primitives.


## Synchronization Mechanisms

You can coordinate processes using synchronization primitives similar to those used in [multithreading](multithread#synchronization-mechanisms). Because their usage is identical, we list them here briefly; see the thread synchronization section for detailed explanations.

### Mutex Lock

A mutex lock is the most basic synchronization mechanism, ensuring that only one process can access a shared resource or code section at a time.

```python
from multiprocessing import Process, Lock

def printer(item, lock):
    with lock:
        print(item)

if __name__ == "__main__":
    lock = Lock()
    processes = []
    for item in range(10):
        p = Process(target=printer, args=(item, lock))
        processes.append(p)
        p.start()
        
    for p in processes:
        p.join()
```

### Semaphore

The concept is the same as semaphores in thread synchronization. It maintains a counter, allowing a limited number of processes to access a resource. It is typically used to limit the number of concurrent accesses to a resource.

```python
from multiprocessing import Process, Semaphore

def worker(sem):
    with sem:
        # critical section of code
        pass

if __name__ == "__main__":
    sem = Semaphore(2)  # Only 2 processes allowed at a time
```

### Condition Variable

A condition variable combines the functionality of locks and events. It allows one or more processes to wait until they are explicitly notified by another process to continue execution.

```python
from multiprocessing import Process, Condition

def worker(cond):
    with cond:
        # wait for notification
        cond.wait()
        # continue processing

if __name__ == "__main__":
    cond = Condition()
```

### Event

Processes can wait for an event to become true, or set or clear an event flag.

```python
from multiprocessing import Process, Event

def wait_for_event(e):
    e.wait()
    # code to execute after event is set

if __name__ == "__main__":
    event = Event()
```

## Demonstration

While isolated memory spaces prevent the data race bugs common to threads, they make inter-process data exchange more complex.

To demonstrate the power of parallel execution across multiple CPU cores, we can rewrite the computational prime factorization script from the multithreading section using `multiprocessing`:

```python
import time
from multiprocessing import Pool


def prime_factors(n):
    """Return a list of the prime factors for a natural number."""
    factors = []

    for i in range(2, int(n**0.5) + 1):
        while n % i == 0:
            factors.append(i)
            n //= i

    if n > 1:
        factors.append(n)

    return factors


def process_range(start, end):
    for i in range(start, end):
        prime_factors(i)


def main():
    num_processes = 72
    start_num = 1000000000
    end_num = 1000010000
    # Round up and clamp with min to stay in bounds, so every number is covered
    step = (end_num - start_num + num_processes - 1) // num_processes

    chunks = [
        (start_num + i * step, min(start_num + (i + 1) * step, end_num)) for i in range(num_processes)
    ]

    start_time = time.perf_counter()

    with Pool(processes=num_processes) as pool:
        pool.starmap(process_range, chunks)

    end_time = time.perf_counter()
    print(f"Execution time: {end_time - start_time:.6f} seconds")


if __name__ == "__main__":
    main()
```

Running the multi-process version takes only 0.8 seconds—a 25x speedup. Given task scheduling overhead and execution differences across cores, this is a substantial performance improvement.
