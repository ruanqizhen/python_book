# 多线程

## 进程和线程

进程和线程都是操作系统中关于任务调度和并发执行的核心概念。它们是操作系统为管理、执行和调度应用程序所使用的基本构建块。

进程是一个独立运行的程序实例，拥有自己的独立内存空间和系统资源。从操作系统的视角看，进程是一个执行中的程序和其状态的组合，包括程序计数器、寄存器、虚拟内存等。线程，是进程内部的一个单独的执行流程。线程在进程内共享同一地址空间和资源，但拥有自己的调用栈、程序计数器和寄存器状态。一个进程可以有多个线程。无论进程还是线程都是由操作系统来调度的。每个进程有自己的独立地址空间，但线程没有。在多核或多处理器系统中，多个线程可以不同的 CPU 内核并行执行。

简单来说：一个应用程序至少有一个进程，一个进程至少有一个线程。

我们之前编写的简单程序，都是只有一个进程一个线程的。接下来我们会讨论一下如何开启多个线程和进程。

Python 中的多线程多少有些尴尬，上文提到：“在多核或多处理器系统中，多个线程可以不同的 CPU 内核并行执行。” 是在一般情况下。但是在默认的带 GIL（全局解释器锁）构建下，Python 程序却做不到这一点：同一时刻只有一个线程能执行 Python 字节码，多线程无法做到多 CPU 并行运行，我们会在本章最后讨论具体原因。虽然不能让多 CPU 并行工作，好在多线程还可以让不同的外设读写并行运行，比如同时访问多个文件、数据库、网页等。所以在过去，Python 的多线程主要用于支持并发 I/O。现在有了[异步 I/O](asyncio)，纯 I/O 并发往往用协程更轻量；但多线程在调用会释放 GIL 的 C 扩展、以及与同步代码打交道时仍然常用。更重要的是，Python 3.13 起出现了 free-threaded（无 GIL）构建，3.14 起正式受支持，多线程并行计算的局面正在改变，同样在本章最后介绍。

尽管如此，多线程作为编程语言一个极为重要的概念，仍然值得我们深入研究一下。

## threading 模块

Python提供了多种方法来创建和管理多线程，其中最常见和直接的方法是使用标准库中的 threading 模块。

### 创建线程

使用 threading.Thread 类可以创建一个新的线程。最常见的方法是提供一个函数作为 Thread 类的构造函数的 target 参数。当线程启动时，这个函数或方法会被调用。使用 Thread 对象的 start() 方法可以启动线程，线程启动的同时，开始运行 target 指向的函数。如果需要等待一个线程完成任务，再继续后续程序，可以使用 Thread 对象的 join() 方法等待线程运行结束：

```python
import threading

def print_numbers():
    for i in range(5):
        print(i)

# 创建线程
thread = threading.Thread(target=print_numbers)

# 启动线程
thread.start()

# 等待线程结束
thread.join()
```

### 线程的命名和标识

我们可以在创建线程时使用 name 参数为其命名，然后通过线程实例的 name 属性或 `threading.current_thread().name` 获取一个线程的名称。每个线程还有一个标识，可以使用 threading.get_ident() 获取。注意它只在线程存活期间唯一，线程退出后，这个标识可能被新线程复用，所以不要把它当作永久唯一的编号来保存。

```python
import threading
import time

def worker():
    # 获取当前线程的名称
    current_thread_name = threading.current_thread().name
    # 获取当前线程的标识
    thread_ident = threading.get_ident()
    
    print(f"{current_thread_name} (ID: {thread_ident}) 开始")
    time.sleep(2)
    print(f"{current_thread_name} (ID: {thread_ident}) 结束")

# 创建两个线程，并给它们命名
thread1 = threading.Thread(target=worker, name="线程1")
thread2 = threading.Thread(target=worker, name="线程2")

thread1.start()
thread2.start()

thread1.join()
thread2.join()

# 输出类似：
# 线程1 (ID: 140173712739104) 开始
# 线程2 (ID: 140173711678240) 开始
# 线程1 (ID: 140173712739104) 结束
# 线程2 (ID: 140173711678240) 结束
```

给线程命名和标识不但可以提高代码可读性和可维护性，还可以方便我们管理和控制线程。如果出现问题，把线程名和标识记录下来，也能帮助我们调试查找问题。

### 线程局部数据

每个线程可以拥有其自己的数据实例，独立于其他线程。这是通过 threading.local() 来实现的。线程局部数据在某些应用中很有用，例如数据库连接、请求上下文等。

以下是一个使用线程局部数据的简单示例：

```python
import threading

# 创建线程局部数据
local_data = threading.local()

def display_data():
    try:
        value = local_data.value
    except AttributeError:
        print("没有数据")
    else:
        print(f"数据是 {value}")

def worker(number):
    # 每个线程根据输入参数设置一个线程局部变量
    local_data.value = number
    display_data()

# 创建两个线程
thread1 = threading.Thread(target=worker, args=(1,))
thread2 = threading.Thread(target=worker, args=(2,))

thread1.start()
thread2.start()

thread1.join()
thread2.join()

# 在主线程中显示线程局部数据
display_data()

# 输出：
# 数据是 1
# 数据是 2
# 没有数据
```

在上述代码中，我们首先定义了一个名为 display_data 的函数，用于显示当前线程的局部数据。然后，我们有一个 worker 函数，它是被多个线程运行的函数。worker 函数有输入参数，创建线程时，可以通过 threading.Thread 函数的 args 参数，把参数传递给 worker 函数。程序的每个线程，都在 worker 函数中设置了线程局部数据 local_data.value。尽管所有线程都使用相同的名字 "value" 来访问它们的线程局部数据，但每个线程都有其自己的独立数据实例，每个线程会维护各自不同的 value 的值。

主线程并没有设置 local_data.value，如果我们在主线程中尝试访问它，程序会抛出一个 AttributeError 异常。

线程局部数据解决的是“每个线程一份”的问题。但在异步代码里，许多任务跑在同一个线程上，threading.local() 就分不清它们了。这时应该用 contextvars 模块：它提供的是“每个上下文一份”的变量，asyncio 的每个任务都有自己的一份上下文，互不干扰。请求 ID、日志上下文这类数据，现在一般都用 contextvars 来传递。


### 守护线程

守护线程（Daemon Thread）是一个在后台运行的线程。它的关键性质是：守护线程不会阻止解释器退出。只要剩下的线程全是守护线程，解释器就会结束进程，守护线程会被直接终止——终止得非常 abrupt，它们的 finally 代码块不保证执行，文件、锁等资源也不保证被妥善释放。这与普通（非守护）线程相反：解释器会等所有非守护线程都结束之后才退出。

守护线程通常用于可以随时丢弃的后台任务，例如监控、心跳、日志转发等。正因为退出时不保证清理，守护线程里不要做“必须写完才能停”的工作，比如存档写到一半被截断，文件就损坏了。守护线程也可以使用 join() 等待其结束，只是在主程序结束时，如果守护线程仍在运行，它会被自动终止，不会阻止主程序退出。如果在守护线程中，再创建一个新线程，新线程被称为“子线程”，它会默认继承其父线程的守护线程状态。

我们可以通过设置线程对象的 daemon 属性来使线程变为守护线程。

```python
import threading
import time

# 定义守护线程执行的函数
def daemon_thread():
    while True:
        print("守护线程正在运行...")
        time.sleep(1)

# 创建守护线程
# 推荐方式 1：在创建时指定
d_thread = threading.Thread(target=daemon_thread, daemon=True)

# 推荐方式 2：设置属性
# d_thread = threading.Thread(target=daemon_thread)
# d_thread.daemon = True

d_thread.start()

# 主程序执行一些任务
for i in range(5):
    print("主程序正在运行...")
    time.sleep(2)

# 主程序结束后，守护线程也将随之结束
print("主程序结束，守护线程也随之结束。")
```

在上述例子中，daemon_thread 函数被设置在守护线程中运行，它本身是个无限循环，会一直打印一些信息。主程序结束时，因为只剩下守护线程，解释器直接退出，守护线程随之被终止。

### 使用类创建线程

除了使用函数作为线程的目标，也可以通过继承 threading.Thread 类并重写其 run 方法来创建线程。

```python
import threading
import time

# 定义一个继承自 threading.Thread 的类
class MyThread(threading.Thread):
    def __init__(self, name, delay):
        super().__init__()
        self.name = name
        self.delay = delay

    def run(self):
        print(f"线程 {self.name} 开始运行")
        for i in range(5):
            time.sleep(self.delay)
            print(f"线程 {self.name} 正在运行，执行 {i + 1} 次")
        print(f"线程 {self.name} 结束运行")

# 创建线程实例
thread1 = MyThread("Thread-1", 1)
thread2 = MyThread("Thread-2", 1.5)

# 启动线程
thread1.start()
thread2.start()

# 等待所有线程完成
thread1.join()
thread2.join()

print("主程序结束")
```

上面的程序定义了一个 MyThread 类，它继承自 threading.Thread。`__init__` 方法用于初始化线程，可以传递线程名称和延时参数。run 方法用于定义线程的具体行为：打印当前线程的信息。程序创建了两个 MyThread 类的实例 thread1 和 thread2，并传入了不同的参数。启动线程和等待线程结束的方法与之前相同。

使用类来创建线程的方法使得代码更加模块化和可复用，同时也便于管理线程的状态和行为。

## 同步机制

同步机制（Synchronization Primitives），也被称为同步原语，是一组用于协调多个线程对共享资源访问的工具。Python 的 threading 模块提供了多种同步机制，用来实现线程安全和避免潜在的竞争条件。

### 互斥锁

互斥锁（Mutex）是最基本的同步机制之一，也被称为锁、资源锁。主要用于保证在给定时刻只有一个线程可以访问某个资源或代码段，防止多个线程同时访问共享资源，从而避免竞争条件或数据不一致的问题。我们可以使用 threading 模块中的 Lock 类来实现线程互斥锁。

我们看下面这个程序：

```python
import threading

# 共享资源
shared_resource = 0

# 一个简单的线程函数，增加共享资源的值
def increase_resource():
    global shared_resource

    for _ in range(100000):  # 大量操作以突出效果
        shared_resource += 1

# 创建线程
thread1 = threading.Thread(target=increase_resource)
thread2 = threading.Thread(target=increase_resource)

# 启动线程
thread1.start()
thread2.start()

# 等待线程完成
thread1.join()
thread2.join()

print(f"最终共享资源的值: {shared_resource}")
```

上面的程序定义了一个共享资源 shared_resource，初始值为 0。它开辟了两个线程，每个线程都做同样的事情：循环 100000 次，每次迭代让 shared_resource 的值增加 1。两个线程，总共就应该运行 200000 次，那么程序运行的最终结果应该是 200000。但实际上，这个程序存在竞态条件，结果不保证是 200000。在早期的 Python 版本和某些机器上，运行结果常常明显小于 200000（比如 170000 左右）；但在现代 CPython 上，由于线程切换间隔和字节码特化，`shared_resource += 1` 很少恰好在读和写之间被打断，你很可能连跑几次都恰好得到 200000。请注意：跑出正确答案不等于没有竞态——竞态的本质是“结果取决于时序”，时序不利时它才会发作，而发作时机不受你控制。想亲眼看到错误，可以把循环次数加大、线程数加多，或者在 free-threaded 构建下运行（那里多个线程真的同时执行，竞态立刻显形）。无论演示能不能复现，下面的加锁写法才是正确的。

出现这样的错误是因为，两个线程同时运行，而 shared_resource 有没被保护起来，那就很可能出现这样的情况： 线程 a 读取了 shared_resource 的数值，比如是 3；然后，线程 b 也读取了它的值，也是 3；然后，线程 a 把新数据 4 写回；最后，线程 b 也把新数据 4 写回。程序对 shared_resource 累加了两次，最终结果却它只增加了 1。

为了避免这样的错误，我们需要在读取 shared_resource 之前，就把它锁住，让其它线程不能再使用它，直到把它的数据修改后，再打开锁，允许其它线程访问。这样就不会有数据冲突了：

```python
import threading

# 共享资源
shared_resource = 0
# 创建一个锁对象
lock = threading.Lock()

# 一个简单的线程函数，增加共享资源的值
def increase_resource():
    global shared_resource

    for _ in range(100000):  # 大量操作以突出效果
        lock.acquire()  # 请求锁
        try:
            shared_resource += 1
        finally:
            lock.release()  # 释放锁

# 创建线程
thread1 = threading.Thread(target=increase_resource)
thread2 = threading.Thread(target=increase_resource)

# 启动线程
thread1.start()
thread2.start()

# 等待线程完成
thread1.join()
thread2.join()

print(f"最终共享资源的值: {shared_resource}")
```

把需要被保护的操作放在 `with lock:` 代码块中，就可以确定这段代码不会被不同的线程同时执行了。如果程序逻辑复杂，无法使用 with 语句，也可以使用 lock.acquire() 函数请求加锁，lock.release() 函数释放锁。运行上面的程序，结果是确定的 200000。

使用互斥锁可以确保每次只有一个线程可以访问和修改共享资源，从而防止数据不一致的问题。在实际应用中，需要注意避免死锁和确保锁能够在任何情况下都被释放。

### 可重入锁

可重入锁（RLock - Reentrant Lock）是一种特殊类型的互斥锁，它允许同一个线程多次请求同一个锁。这意味着如果同一个线程已经获得了这个锁，它可以再次获得而不会发生死锁。它通常被用于递归函数中。

```python
import threading
import time

# 创建一个可重入锁
reentrant_lock = threading.RLock()

# 一个递归函数，它会重复获取同一个锁
def recursive_function(count):
    if count > 0:
        with reentrant_lock:
            print(f"线程 {threading.current_thread().name} 获取了锁，计数为 {count}")
            time.sleep(0.1)
            recursive_function(count - 1)

# 线程函数
def thread_function():
    with reentrant_lock:
        recursive_function(3)

# 创建并启动线程
thread1 = threading.Thread(target=thread_function, name="Thread-1")
thread2 = threading.Thread(target=thread_function, name="Thread-2")

thread1.start()
thread2.start()

thread1.join()
thread2.join()

print("主程序结束")
```

上面的程序定义了一个可重入锁 reentrant_lock。 recursive_function 是一个递归函数，它在每次递归调用时尝试获取同一个锁。由于 recursive_function 函数在被同一个线程调用时会多次尝试获取同一个锁，因此，它必须使用可重入锁。如果使用普通的互斥锁，程序将会死锁，因为锁无法被同一个线程多次获取。可重入锁解决了这个问题，使得同一个线程可以安全地多次获取同一个锁。


### 信号量

信号量（Semaphore）是一个更高级同步机制，用于控制对共享资源的访问。它维护了一个内部计数器，可以限制对资源的访问数量，例如，限制对数据库的并发访问数。线程可以通过增加或减少计数器来获得或释放资源。

以下是一个使用信号量的示例，其中模拟了对有限资源（如数据库连接）的并发访问：

```python
import threading
import time
import random

# 创建一个信号量，最多允许两个线程同时访问共享资源
semaphore = threading.Semaphore(2)

def access_resource(thread_number):
    print(f"线程 {thread_number} 正在请求访问资源")
    # 请求信号量
    semaphore.acquire()
    print(f"线程 {thread_number} 获得了访问权限")
    # 模拟资源访问
    time.sleep(random.uniform(0.1, 1.0))
    print(f"线程 {thread_number} 完成了访问")
    # 释放信号量
    semaphore.release()

# 创建并启动线程
threads = []
for i in range(5):
    thread = threading.Thread(target=access_resource, args=(i,))
    threads.append(thread)
    thread.start()

# 等待所有线程完成
for thread in threads:
    thread.join()

print("所有线程访问完毕")
```

在这个示例中，我们创建了一个信号量 semaphore，它允许最多两个线程同时访问共享资源。 access_resource 函数模拟了线程请求访问共享资源的过程。线程首先请求信号量，如果获得信号量，则访问资源；访问完成后，释放信号量。程序创建了五个线程来模拟并发访问共享资源的情况。每个线程启动后，都会尝试获取信号量。由于信号量的大小为 2，因此最多只有两个线程可以同时访问资源。

使用信号量是一种有效控制对有限数量资源的并发访问的方法，可以防止资源过载并保证系统稳定。


### 条件变量

条件变量（Condition）是一种同步机制，用于线程间的协调。条件变量允许一个或多个线程在某些条件成立之前挂起执行，并且允许另一个线程在条件满足时唤醒一个或所有等待的线程。

以下是使用条件变量的示例，模拟了生产者-消费者问题：

```python
import threading
import time
import random

# 商品列表
items = []
# 创建条件变量
condition = threading.Condition()

# 生产者类
class Producer(threading.Thread):
    def run(self):
        global items
        for i in range(5):
            time.sleep(random.uniform(0.1, 1.0))  # 模拟生产时间
            item = f'商品{i}'
            with condition:
                items.append(item)
                print(f'{self.name} 生产了 {item}')
                condition.notify()  # 通知消费者

# 消费者类
class Consumer(threading.Thread):
    def run(self):
        global items
        consumed = 0
        while consumed < 5:  # 与生产者数量一致，消费完即退出，避免无限等待
            with condition:
                # 使用 while 循环检查条件，防止虚假唤醒或资源被抢占
                while not items:  
                    print(f'{self.name} 等待商品...')
                    condition.wait()  # 等待商品
                
                item = items.pop(0)
                print(f'{self.name} 消费了 {item}')
                consumed += 1
            time.sleep(random.uniform(0.1, 1.0))  # 模拟消费时间

# 创建并启动生产者和消费者线程
producer = Producer(name='生产者')
consumer = Consumer(name='消费者')
consumer.daemon = True  # 设为守护线程，主程序结束时自动退出，避免 join 永久阻塞

producer.start()
consumer.start()

producer.join()
consumer.join()
```

在这个示例中，我们定义了一个共享的商品列表 items 和一个条件变量 condition。Producer 类表示生产者，它生产商品并将其添加到 items 列表中，然后通过 condition.notify() 通知消费者。Consumer 类表示消费者，它等待商品可用（通过 condition.wait()），然后从 items 列表中消费商品。程序创建了一个生产者线程和一个消费者线程，分别执行生产者和消费者的逻辑。生产者在生产完商品后通知消费者，而消费者在没有商品可消费时等待。这种方式有效地协调了生产者和消费者之间的行为，防止了资源的冲突和不必要的忙等。


### 用 queue.Queue 做生产者-消费者

上面用条件变量手写生产者-消费者，是为了讲清同步机制的原理。但在实际代码里，生产者-消费者几乎不用自己拼：标准库的 queue.Queue 已经把锁、条件变量、等待与唤醒都封装好了，而且是线程安全的。生产者 put()、消费者 get()，队列空时 get() 自动阻塞，队列满时（设置了 maxsize）put() 自动阻塞：

```python
import queue
import threading

q = queue.Queue(maxsize=10)

def producer():
    for i in range(5):
        q.put(f"商品{i}")
    q.put(None)   # 用 None 通知消费者结束

def consumer():
    while (item := q.get()) is not None:
        print(f"消费 {item}")
        q.task_done()

t1 = threading.Thread(target=producer)
t2 = threading.Thread(target=consumer)
t1.start(); t2.start()
t1.join(); t2.join()
```

记住这个原则：能用 queue.Queue 传递数据的，就不要用共享列表加条件变量。手写同步原语只在 Queue 表达不了的场景才值得。

### 事件

事件（Event）是一个简单的同步机制，用于在线程之间发送信号。事件对象管理一个内部标志，该标志可以通过 set() 方法设置为真，通过 clear() 方法设置为假，通过 wait() 方法等待标志为真。

以下是使用事件（Event）的多线程示例，其中一个线程将等待事件被另一个线程触发：

```python
import threading
import time

# 创建一个事件对象
event = threading.Event()

# 等待事件的线程
def waiter(event):
    print("等待者线程: 正在等待事件")
    event.wait()
    print("等待者线程: 事件已发生，继续执行")

# 触发事件的线程
def trigger(event):
    print("触发者线程: 正在处理一些事情")
    time.sleep(2)  # 模拟一些工作
    print("触发者线程: 工作完成，触发事件")
    event.set()

# 创建并启动线程
waiter_thread = threading.Thread(target=waiter, args=(event,))
trigger_thread = threading.Thread(target=trigger, args=(event,))

waiter_thread.start()
trigger_thread.start()

waiter_thread.join()
trigger_thread.join()

print("主程序结束")
```

在这个示例中，我们创建了一个事件对象 event。我们使用 event.wait() 把一个线程在事件被触发前挂起。trigger 函数表示触发事件的线程。它模拟了一些处理过程，然后使用 event.set() 触发事件。程序分别创建并启动了表示等待者和触发者的线程。等待者线程在事件被触发之前会暂停执行，而触发者线程在完成某些工作后触发该事件，从而允许等待者线程继续执行。这种方式在需要线程间协调操作时非常有用。


## 线程池：现代入口

实际项目里很少直接裸用 Thread 再逐个 join。更常见的入口是 concurrent.futures.ThreadPoolExecutor：它维护一组工作线程，你把任务提交进去，拿回一个 Future 对象，之后用 future.result() 取结果（任务里抛出的异常也会在这里重新抛出）。它特别适合“并发做一批 I/O 操作”的场景，比如同时下载多个网页、查询多个接口：

```python
from concurrent.futures import ThreadPoolExecutor

def fetch(url):
    ...   # 同步的网络请求，等待期间会释放 GIL
    return url

urls = ["https://example.com/a", "https://example.com/b"]

with ThreadPoolExecutor(max_workers=8) as pool:
    # map 保持输入顺序，逐个产出结果
    for result in pool.map(fetch, urls):
        print(result)
```

离开 with 代码块时，线程池会等所有任务完成再关闭。max_workers 对 I/O 密集任务可以远大于 CPU 核数；对 CPU 密集任务，在默认带 GIL 的构建下开再多线程也没有用，那是多进程（或 free-threaded 构建）的活。

## 死锁

多线程程序经常遇到的一个问题是死锁：两个或多个线程无法继续执行，因为每个线程都在等待其他线程释放它所需要的资源。这导致所有线程都陷入了一种相互等待的状态，无法继续执行。

下面是一个死锁的简单例子：

```python
import threading

# 创建两把锁
lock1 = threading.Lock()
lock2 = threading.Lock()

def worker1():
    with lock1:
        print("线程 1 获得锁 1")
        with lock2:
            print("线程 1 获得锁 2")

def worker2():
    with lock2:
        print("线程 2 获得锁 2")
        with lock1:
            print("线程 2 获得锁 1")

# 创建并启动线程
t1 = threading.Thread(target=worker1)
t2 = threading.Thread(target=worker2)

t1.start()
t2.start()

t1.join()
t2.join()

print("Finished")
```

在上述代码中，两个工作线程试图以不同的顺序获取两把锁。如果 worker1 获得了 lock1，同时 worker2 获得了 lock2，那么每个工作线程都会等待另一个工作线程释放其所需的锁，从而导致死锁。

有一些常用的方法避免死锁，比如可以固定锁的获取顺序：确保所有线程总是按相同的顺序请求锁。这可以消除循环等待，从而避免死锁。修改上述代码，确保两个工作线程都首先尝试获取 lock1，然后再获取 lock2：

```python
def worker1():
    with lock1:
        print("线程 1 获得锁 1")
        with lock2:
            print("线程 1 获得锁 2")

def worker2():
    with lock1:  # 修改这里
        print("线程 2 获得锁 1")
        with lock2:
            print("线程 2 获得锁 2")
```

除了采用固定加锁顺序，还可以设置尝试获取锁的超时时间。这样，如果线程在超时时间内没有获得锁，它可以放弃，回退，并在稍后再次尝试，或者采取其他补救措施。此外，也可以使用特定的算法或工具来检测死锁，然后采取措施打破死锁。这种方法在更复杂的系统中可能会更有效。


## 全局解释锁

我们先编写一个计算质因数分解的函数：

```python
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

# 测试
num = 48758440894340
print(prime_factors(num))  # 输出： [2, 2, 5, 17, 143407179101]
```

当输入是个很大的整数时，这个程序需要运算比较长的时间。比如下面这个程序，对 10000 个数进行质因数分解：

```python
import time

start_time = time.perf_counter()  # 记录开始时间
for i in range(1000000000, 1000010000):
    prime_factors(i)
end_time = time.perf_counter()  # 记录结束时间
print(f"程序运行时间: {end_time - start_time:.6f} 秒")
```

在笔者电脑上（默认带 GIL 的构建）它总共耗时 20.3 秒。速度非常慢，不过笔者的电脑有 72 个 CPU 内核，所以如果把任务平均分派给 72 个内核，同时运行，应该速度会快很多吧。把上面的程序改写成多线程程序：

```python
import time
import threading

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

def threaded_prime_factors(start, end):
    for i in range(start, end):
        prime_factors(i)

def main():
    start_time = time.perf_counter()

    num_threads = 72
    numbers = range(1000000000, 1000010000)
    step = len(numbers) // num_threads
    threads = []

    for i in range(num_threads):
        # 根据线程数分割数字范围
        start = numbers[i * step]
        if i == num_threads - 1:
            end = numbers.stop
        else:
            end = numbers[(i + 1) * step]
        # 创建并启动线程
        t = threading.Thread(target=threaded_prime_factors, args=(start, end))
        threads.append(t)
        t.start()

    # 等待所有线程完成
    for t in threads:
        t.join()

    end_time = time.perf_counter()
    print(f"程序运行时间: {end_time - start_time:.6f} 秒")

if __name__ == "__main__":
    main()
```

再次运行，耗时19.9 秒，刨去误差，这个多线程程序运行时间与单线程似乎毫无差别。注意，这个结论只对默认的带 GIL 构建成立；如果换成下面介绍的 free-threaded 构建运行同样的程序，72 个线程真的能分到多个核心上，耗时会大幅下降，结论正好反转。

造成性能无法提高的原因是由于 Python 的全局解释器锁（GIL - the Global Interpreter Lock）的存在。CPython 先把源码编译成字节码，再由虚拟机逐条执行。在默认构建下，当一个线程想要执行 Python 字节码时，它必须首先获取 GIL。这是出于保护解释器内部数据结构的考虑，但造成的结果是，即便程序是多线程的，每一个时刻也只能有一个线程在运行 Python 代码。（在等待 I/O、或调用释放 GIL 的 C 扩展时，线程会放开 GIL，所以 I/O 并发和 NumPy 这类库的并行计算不受此限。）

由于 GIL 的存在，在默认构建下多线程程序不一定会加快执行速度，尤其是 CPU 密集型的任务；但对于 I/O 密集型任务还是有帮助的。只不过，有了异步 I/O，纯 I/O 并发用协程往往更轻量。

为了利用上多 CPU，传统做法是把上面的多线程程序改为[多进程](multiprocess)。不过现在还有两个新选项。

### free-threaded 构建：没有 GIL 的 Python

Python 3.13 引入了 free-threaded（自由线程）构建，3.14 起正式受支持，3.15 起有了稳定的 ABI。它是一个单独的构建版本（安装包名字里通常带 t，比如 python3.14t），默认构建仍然带 GIL，下载时需要特意选择。在 free-threaded 构建下，GIL 被移除，多个线程可以真正同时在多个核心上执行 Python 代码，上面的质因数分解实验结论会反转。

可以用下面的代码判断当前解释器有没有 GIL：

```python
import sys
print(sys._is_gil_enabled())   # True 表示带 GIL，False 表示 free-threaded
```

代价也要说清楚。其一，单线程性能目前仍有一定损失，纯单线程程序在 free-threaded 构建上可能比默认构建慢一些。其二，C 扩展需要为 free-threaded 重新编译并声明支持；如果某个扩展还没适配，导入它时解释器可能会自动重新启用 GIL，程序不知不觉又回到单线程执行。其三，也是最容易被忽略的：以前靠 GIL“碰巧”没有发作的竞态（比如本章开头的累加示例），在 free-threaded 下会真实地、频繁地发作。也就是说，共享数据的代码必须老老实实加锁或用 Queue 传递，不能再指望 GIL 兜底。

### 子解释器：一个进程里的多个解释器

另一个选项是子解释器。Python 3.14 起，标准库提供了 concurrent.interpreters 模块（PEP 734），可以在同一个进程里创建多个相互隔离的解释器，每个解释器有自己的 GIL，因此能真正并行执行 Python 代码，又省去了多进程的启动和通信开销。配合 concurrent.futures.InterpreterPoolExecutor，用法和线程池、进程池几乎一样：

```python
from concurrent.futures import InterpreterPoolExecutor

def square(x):
    return x * x

if __name__ == "__main__":
    with InterpreterPoolExecutor() as pool:
        print(list(pool.map(square, range(5))))
```

子解释器之间不共享普通 Python 对象，传过去的函数和数据同样要经过序列化，这一点和多进程类似。它适合“纯 Python 计算、想并行、又不想付多进程开销”的场景；生态和工具支持还在成熟中，选型时可以把它和多进程、free-threaded 一起比较。
