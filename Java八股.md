# §1 Java基础

# §2 Java集合

### 哈希冲突的解决方式有哪些?

- 拉链法
- 开放地址法：线性探测、二次探测、伪随机探测。
- 再哈希法

### ThreadLocal为什么会导致内存泄漏？

每个`Thread`内部维护一个`ThreadLocalMap`实例。`ThreadLocalMap`本质上是`Map<K=ThreadLocal<T>, V=T>`，通过内部维护的一个`Entry[]`数组作为哈希表来实现。`Entry`继承了`WeakReference<ThreadLocal>`并添加了`Object value`字段，弱引用`ThreadLocal`，强引用`Object value`。每次调用`ThreadLocal.get()/set()`时，程序会查找当前`Thread`对应的`ThreadLocalMap`实例，查找当前`ThreadLocal`对应的键值对`Entry`，然后返回值。

只要线程未销毁，`Thread -> ThreadLocalMap --> Entry[] --> Entry --> V value`这条强引用链就一直存活，导致内存泄漏。所以必须在线程执行完每个任务后，手动调用`threadLocal.remove()`。

`Entry`必须弱引用`ThreadLocal`。因为`ThreadLocalMap`在`get()/set()`时会顺便探测`Entry`的`K = ThreadLocal`是否仍然存在，如果不存在则顺便撤销对`V = Object`的强引用，供GC回收。

### Java/JDK新版本的特性有哪些？

从开发便利的角度来说，JDK新版本有以下特性。
- JDK 8：Lambda表达式、Stream API、Optional类、CompletableFuture
	- Lambda表达式：替代`Runnable`/`Comparator`等匿名内部类，通过`::`语法获取一个已有方法的引用
	- Stream API：对集合数据进行链式操作，例如筛选/排序/统计
	- Optional类：解决NPE问题，使用`.ifPresent()`处理对象非空，使用`.orElseThrow()`处理对象为空，使用`.orElse()`处理对象为空的兜底。
- JDK 11：ZGC
- JDK 17：`switch-case`箭头语法糖
- JDK 21：分代ZGC、字符串模板(类似于Python的`f-string`)、虚拟线程
	- 虚拟线程：由JVM管理线程，一个系统级线程可以对应多个虚拟线程。
- JDK 25：灵活的构造函数体、作用域值
	- 灵活的构造函数体：原先子类的构造函数必须在第一行代码的位置引用父类的构造函数`super()`，现在可以延后执行，只要不提前引用正在构造的实例。
	- 作用域值：在线程之间共享不可变的变量。`ScopedValues`适用于虚拟线程，性能优于适用于线程的`ThreadLocal`。

## §2.A 编程题

### 手写HashMap

手写HashMap，只要求实现最基本的插入和查找操作。这里我们使用哈希映射到`Entries[]`数组+链表尾插法（即**拉链法**）。

```java
class CustomizedHashMap<K, V> {

    static class Entry<K, V> {
        K key; V value; Entry<K, V> next;
        public Entry(K key, V value) {
            this.key = key; this.value = value; this.next = null;
        }
    }
    private Entry<K, V>[] entries;


    private static final int INITIAL_CAPACITY = 16;
    @SuppressWarnings("unchecked") public CustomizedHashMap(int capacity) {
        entries = (Entry<K, V>[]) new Entry[capacity];
    }
    public CustomizedHashMap() {
        this(INITIAL_CAPACITY);
    }


    private int getIndex(K key) { return key.hashCode() & 0x7FFFFFFF % entries.length; }
    public void put(K key, V value) {
        Entry<K, V> entry = new Entry<>(key, value);
        int index = getIndex(key);
        Entry<K, V> existEntry = entries[index];
        if (existEntry == null) {
            entries[index] = entry;
        } else {
            while(existEntry.next != null) {
                if(!existEntry.key.equals(key)) {
                    existEntry = existEntry.next; continue;
                }
                existEntry.value = value; return;
            }
            if(existEntry.key.equals(key)) {
                existEntry.value = value; return;
            }
            existEntry.next = entry;
        }
    }
    public V get(K key) {
        int index = getIndex(key);
        Entry<K, V> existEntry = entries[index];
        while(existEntry != null) {
            if(existEntry.key.equals(key)) {
                return existEntry.value;
            }
            existEntry = existEntry.next;
        }
        return null;
    }
    public void remove(K key) {
        int index = getIndex(key);
        Entry<K, V> existEntry = entries[index];
        if(existEntry == null) { return; } // 特判空链表
        if(existEntry.key.equals(key)) { entries[index] = existEntry.next; return; } // 特判头结点
        Entry<K, V> prevEntry = existEntry, curEntry = existEntry.next;
        while(curEntry != null) {
            if(curEntry.key.equals(key)) {
                prevEntry.next = curEntry.next;
                return;
            }
            prevEntry = curEntry; curEntry = curEntry.next;
        }
    }
}
```

### 手写LRU

`HashMap` + 模拟双向链表。

```java
class LRUCache {
    static class LinkedNode {
        int key, value;
        LinkedNode prev, next;
        public LinkedNode() { }
        public LinkedNode(int key, int value) { this.key = key; this.value = value; }
    }

    private Map<Integer, LinkedNode> cache = new HashMap<Integer, LinkedNode>();
    private int size = 0, capacity;
    private LinkedNode head = new LinkedNode(), tail = new LinkedNode();

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail; tail.prev = head;
    }

    private void pushHeadNode(LinkedNode node) {
        node.prev = head; node.next = head.next;
        head.next.prev = node; head.next = node;
    }
    private void removeNode(LinkedNode node) {
        node.prev.next = node.next; node.next.prev = node.prev;
    }

    public int get(int key) {
        LinkedNode node = cache.get(key);
        if(node == null) { return -1; }
        removeNode(node); pushHeadNode(node);
        return node.value;
    }

    public void put(int key, int value) {
        LinkedNode node = cache.get(key);
        if(node == null) {
            node = new LinkedNode(key, value);
            cache.put(key, node); pushHeadNode(node); ++size;
            while(size > capacity) { cache.remove(tail.prev.key); removeNode(tail.prev); --size; }
        } else {
            node.value = value;
            removeNode(node); pushHeadNode(node);
        }
    }
}
```

Java提供的`LinkedHashMap`直接覆盖了LRU的需求，但是面试大概率不让用。

```java
class LRUCache {
    private LinkedHashMap<Integer, Integer> map;
    
    public LRUCache(int capacity) {
        map = new LinkedHashMap<>(capacity, 0.75F, true) { // accessOrder = true, 否则为行为类似于队列
            @Override protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
                return size() > capacity;
            }
        };
    }

    public int get(int key) {
        return map.getOrDefault(key, -1);
    }
    public void put(int key, int value) {
        map.put(key, value);
    }
}
```

# §3 Java并发

### 线程池的状态有哪些？线程池是如何回收非核心线程的？

`ThreadPoolExecutor`使用一个`AtomicInteger`同时维护两个值：线程池状态、当前线程数量。

```mermaid
graph LR
	RUNNING["RUNNING<br/>接受新任务，执行队列任务"] --"shutdown()"--> SHUTDOWN["SHUTDOWN<br/>不接受新任务，执行队列任务"]
	RUNNING --"shutdownNow()"--> STOP["STOP<br/>不接受新任务，中断队列任务"]
	SHUTDOWN & STOP --"工作队列为空<br/>当前线程数为0"--> TIDYING --> TERMINATED
```

`ThreadPoolExecutor`定义了内部类`Worker {Thread, Runnable}`，并且实现了`Runnable`接口的`run()`方法。多个`Worker`使用`HashSet<Worker>`统一管理。
- 本质上是`Thread`被工作队列阻塞，主动申领`Runnable`。
- `Thread`并无`(非)核心线程`的标记，如果当前`总线程数>核心线程数`，则自动判定为`非核心线程`。

**提交任务并创建线程**：如果需要创建线程，则初始化一个`Worker`。由于`Worker`实现了`Runnable`接口，因此初始化`Thread`时用的是`new Thread(worker)`。随后使用JVM提供的`SharedThreadContainer`启动`Worker.thread`，这个`Thread`启动后会调用`worker.run()`，通过其中`task.run()`执行任务。

**非核心线程空闲超时自动回收**：`Thread`从“等待阻塞队列”的状态中超时中断，如果此时`总线程数>核心线程数`，则判定为`非核心线程`，从`HashSet<Worker>`中移除后自动终止即可。

### 如何配置线程池的参数？

- **快速响应请求**：**加大线程数量，工作队列长度设置为`0`**，从而禁止暂存请求，保证快速响应。例如用户发起实时请求查看页面，如果半天都加载不出来，用户可能就放弃查看了。
- **离线批量任务**：**按CPU核心设置线程数量，加大工作队列长度**，从而避免CPU利用率不足或频繁上下文切换，加大吞吐量。

MySQL的连接池是优先创建新线程，其次等待最大超时时间。
JDK的线程池是优先将任务放入队列中暂存，其次创建非核心线程。因此Tomcat对于网络IO的场景，并没有使用JDK的线程池，而是自己实现了一版，优先创建非核心线程，其次放入队列中暂存。

不要使用无界队列，否则任务积压过多会占用大量内存空间，频繁触发Full GC，导致服务不可用。

## §3.A 编程题

### 两个线程交替打印奇偶数

1. 使用`wait()/notify()`。

```java
public class SingletonDemo {  
    private static int count = 0;  
    public static void main(String[] args) {  
        Object lock = new Object();  
        Thread thread_1 = new Thread(() -> {  
            while(true) {  
                synchronized (lock) {  
                    while(count % 2 == 1) {  
                        try { lock.wait(); } catch (InterruptedException e) { throw new RuntimeException(e); }  
                    }  
                    System.out.println(count++);  
                    lock.notifyAll();  
                }  
            }  
        });  
        Thread thread_2 = new Thread(()->{  
            while(true) {  
                synchronized (lock) {  
                    while(count % 2 == 0) {  
                        try { lock.wait(); } catch (InterruptedException e) { throw new RuntimeException(e); }  
                    }  
                    System.out.println(count++);  
                    lock.notifyAll();  
                }  
            }  
        });  
        thread_1.start();  
        thread_2.start();  
    }  
}
```

2. 使用`Semaphore`。

```java
public class SingletonDemo {
    private static Semaphore semaphore_1 = new Semaphore(1);
    private static Semaphore semaphore_2 = new Semaphore(0);
    private static int count = 0;
    public static void main(String[] args) {
        Thread thread_1 = new Thread(() -> {
            while(true) {
                try { semaphore_1.acquire(); } catch (InterruptedException e) { throw new RuntimeException(e); }
                System.out.println(count++);
                semaphore_2.release();
            }
        });
        Thread thread_2 = new Thread(()->{
            while(true) {
                try { semaphore_2.acquire(); } catch (InterruptedException e) { throw new RuntimeException(e); }
                System.out.println(count++);
                semaphore_1.release();
            }
        });
        thread_1.start();
        thread_2.start();
    }
}
```

### 三个线程交替打印ABC

1. 使用`Semaphore`。

```java
public class Main {
    private static Semaphore semaphore_1 = new Semaphore(1);
    private static Semaphore semaphore_2 = new Semaphore(0);
    private static Semaphore semaphore_3 = new Semaphore(0);
    private static int count = 0;
    public static void main(String[] args) {
        Thread thread_1 = new Thread(()->{
            while(true) {
                try { semaphore_1.acquire(); } catch (InterruptedException e) { throw new RuntimeException(e); }
                System.out.println("A");
                semaphore_2.release();
            }
        });
        Thread thread_2 = new Thread(()->{
            while(true) {
                try { semaphore_2.acquire(); } catch (InterruptedException e) { throw new RuntimeException(e); }
                System.out.println("B");
                semaphore_3.release();
            }
        });
        Thread thread_3 = new Thread(()->{
            while(true) {
                try { semaphore_3.acquire(); } catch (InterruptedException e) { throw new RuntimeException(e); }
                System.out.println("C");
                semaphore_1.release();
            }
        });
        thread_1.start();
        thread_2.start();
        thread_3.start();
    }
}
```

2. 使用`ReentrantLock`与`Condition`。

```java
public class Main {
    private static ReentrantLock reentrantLock = new ReentrantLock();
    private static Condition condition_1 = reentrantLock.newCondition();
    private static Condition condition_2 = reentrantLock.newCondition();
    private static Condition condition_3 = reentrantLock.newCondition();
    private static int state = 0;
    public static void main(String[] args) {
        Thread thread_1 = new Thread(() -> {
            while(true) {
                reentrantLock.lock();
                while(state % 3 != 0) { try { condition_1.await(); } catch (InterruptedException e) { throw new RuntimeException(e); } }
                System.out.println("A"); ++state;
                condition_2.signalAll();
                reentrantLock.unlock();
            }
        });
        Thread thread_2 = new Thread(()->{
            while(true) {
                reentrantLock.lock();
                while(state % 3 != 1) { try { condition_2.await(); } catch (InterruptedException e) { throw new RuntimeException(e); } }
                System.out.println("B"); ++state;
                condition_3.signalAll();
                reentrantLock.unlock();
            }
        });
        Thread thread_3 = new Thread(()->{
            while(true) {
                reentrantLock.lock();
                while(state % 3 != 2) { try { condition_3.await(); } catch (InterruptedException e) { throw new RuntimeException(e); } }
                System.out.println("C"); ++state;
                condition_1.signalAll();
                reentrantLock.unlock();
            }
        });
        thread_1.start();
        thread_2.start();
        thread_3.start();
    }
}
```

### 高性能并发安全自增计数器

1. 原子类`AtomicInteger`：通过乐观锁CAS实现，但是高竞争时CPU空转，缓存失效率高。

```java
public class Main {
    public static AtomicInteger counter = new AtomicInteger();
    public static void main(String[] args) throws InterruptedException {
        ExecutorService executorService = Executors.newFixedThreadPool(100);
        // long start_time = System.currentTimeMillis();
        for(int i = 1; i <= 100; ++i) {
            executorService.submit(()->{
                for(int j = 1; j <= 100; ++j) { counter.getAndIncrement(); }
            });
        }
        executorService.shutdown();
        executorService.awaitTermination(Long.MAX_VALUE, TimeUnit.NANOSECONDS);
        // long end_time = System.currentTimeMillis();
        System.out.println("Counter: " + counter.get());
        // System.out.println("Time cost: " + (end_time - start_time)); // 224ms
    }
}
```

2. 原子类`LongAdder`：拆分成若干`Cell[] { volatile long; }`

```java
public class Main {
    public static LongAdder counter = new LongAdder();
    public static void main(String[] args) throws InterruptedException {
        ExecutorService executorService = Executors.newFixedThreadPool(100);
        // long start_time = System.currentTimeMillis();
        for(int i = 1; i <= 100; ++i) {
            executorService.submit(()->{
                for(int j = 1; j <= 100000; ++j) { counter.add(1); }
            });
        }
        executorService.shutdown();
        executorService.awaitTermination(Long.MAX_VALUE, TimeUnit.NANOSECONDS);
        // long end_time = System.currentTimeMillis();
        System.out.println("Counter: " + counter.sum());
        // System.out.println("Time cost: " + (end_time - start_time)); // 54ms
    }
}
```

### 三个线程指定执行顺序

1. `join()`

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Thread thread_1 = new Thread(()->{
            System.out.printf("%s: Done.\n", Thread.currentThread().getName());
        });
        Thread thread_2 = new Thread(()->{
            try { thread_1.join(); } catch (InterruptedException e) { throw new RuntimeException(e); }
            System.out.printf("%s: Done.\n", Thread.currentThread().getName());
        });
        Thread thread_3 = new Thread(()->{
            try { thread_2.join(); } catch (InterruptedException e) { throw new RuntimeException(e); }
            System.out.printf("%s: Done.\n", Thread.currentThread().getName());
        });
        thread_1.start();
        thread_2.start();
        thread_3.start();
    }
}
```

2. `CountDownLatch`

```java
public class Main {
    public static CountDownLatch countDownLatch_1 = new CountDownLatch(1);
    public static CountDownLatch countDownLatch_2 = new CountDownLatch(1);
    public static void main(String[] args) throws InterruptedException {
        Thread thread_1 = new Thread(()->{
            System.out.printf("%s: Done.\n", Thread.currentThread().getName());
            countDownLatch_1.countDown();
        });
        Thread thread_2 = new Thread(()->{
            try { countDownLatch_1.await(); } catch (InterruptedException e) { throw new RuntimeException(e); }
            System.out.printf("%s: Done.\n", Thread.currentThread().getName());
            countDownLatch_2.countDown();
        });
        Thread thread_3 = new Thread(()->{
            try { countDownLatch_2.await(); } catch (InterruptedException e) { throw new RuntimeException(e); }
            System.out.printf("%s: Done.\n", Thread.currentThread().getName());
        });
        thread_1.start();
        thread_2.start();
        thread_3.start();
    }
}
```

3. `CompletableFuture`

```java
public class Main {
    public static void main(String[] args) {
        CompletableFuture<Void> future_1 = CompletableFuture.runAsync(()->{
            System.out.println("A");
        });
        CompletableFuture<Void> future_2 = future_1.thenRunAsync(()->{
            System.out.println("B");
        });
        CompletableFuture<Void> future_3 = future_2.thenRunAsync(()->{
            System.out.println("C");
        });
    }
}
```

### 生产者与消费者的等待队列模型

使用`BlockingQueue`。

```java
public class SingletonDemo {
    private static final Integer SIZE_MAX = 5;
    private static final BlockingQueue<Integer> queue = new ArrayBlockingQueue<Integer>(SIZE_MAX);
    static class Producer {
        private static void produce(Integer item) throws InterruptedException {
            synchronized (queue) {
                while(queue.size() == SIZE_MAX) { queue.wait(); }
                queue.put(item);
                queue.notifyAll();
            }
        }
    }
    static class Consumer {
        private static void consume() throws InterruptedException {
            synchronized (queue) {
                while(queue.size() == 0) { queue.wait(); }
                Integer item = queue.take(); System.out.println(item);
                queue.notifyAll();
            }
        }
    }
    public static void main(String[] args) {
        Thread producer_thread = new Thread(()->{
            for(int i = 1; i <= 100; ++i) {
                try { Producer.produce(i); } catch (InterruptedException e) { throw new RuntimeException(e); }
            }
        });
        Thread consumer_thread = new Thread(()->{
            for(int i = 1; i <= 100; ++i) {
                try { Consumer.consume(); } catch (InterruptedException e) { throw new RuntimeException(e); }
            }
        });
        producer_thread.start();
        consumer_thread.start();
    }
}
```

### 手写线程池

```java
class YanerThreadPool {

    static class YanerWorkerThread extends Thread {
        private final BlockingQueue<Runnable> taskQueue;
        private final long keepAliveTime;
        private final List<YanerWorkerThread> threads;
        public YanerWorkerThread(BlockingQueue<Runnable> taskQueue, long keepAliveTime, List<YanerWorkerThread> threads) {
            this.taskQueue = taskQueue;
            this.keepAliveTime = keepAliveTime;
            this.threads = threads;
        }
        @Override public void run() {
            long lastActiveTime = System.currentTimeMillis();
            while(!Thread.currentThread().isInterrupted() && !taskQueue.isEmpty()) {
                try {
                    Runnable task = taskQueue.poll(keepAliveTime, TimeUnit.MILLISECONDS);
                    if(task == null && System.currentTimeMillis() - lastActiveTime >= keepAliveTime) {
                        threads.remove(this); break; // 超时终止进程
                    } else if(task != null) {
                        task.run(); continue;
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                    threads.remove(this);
                }
            }
        }
    }

    interface YanerRejectedExecutionHandler {
        void rejectedExecution(Runnable runnable, YanerThreadPool threadPool);
    }
    static class DiscardPolicy implements YanerRejectedExecutionHandler {
        @Override public void rejectedExecution(Runnable runnable, YanerThreadPool threadPool) { ; /* 直接忽略 */ }
    }
    static class AbortPolicy implements YanerRejectedExecutionHandler {
        @Override public void rejectedExecution(Runnable runnable, YanerThreadPool threadPool) { throw new RuntimeException("TaskQueue is full"); }
    }

    private final int initSize;
    private final int maxSize;
    private final int coreSize;
    private final int queueSize;
    private final BlockingQueue<Runnable> taskQueue;
    private final List<YanerWorkerThread> threads;
    private final YanerRejectedExecutionHandler rejectedExecutionHandler;
    private final long keepAliveTime;
    private volatile boolean isShutdown = false;
    public YanerThreadPool(int initSize, int maxSize, int coreSize, int queueSize, YanerRejectedExecutionHandler rejectedExecutionHandler, long keepAliveTime) {
        this.initSize = initSize;
        this.maxSize = maxSize;
        this.coreSize = coreSize;
        this.queueSize = queueSize;
        this.taskQueue = new LinkedBlockingQueue<>(queueSize);
        this.threads = new ArrayList<>(initSize);
        this.rejectedExecutionHandler = rejectedExecutionHandler;
        this.keepAliveTime = keepAliveTime;
        for(int i = 0; i < this.initSize; ++i) {
            YanerWorkerThread workerThread = new YanerWorkerThread(taskQueue, keepAliveTime, threads);
            workerThread.start();
            threads.add(workerThread);
        }
    }
    public YanerThreadPool() {
        this(4, 16, 8, 256, new AbortPolicy(), 3000);
    }

    private void addWorkerThread(Runnable task) throws InterruptedException {
        YanerWorkerThread workerThread = new YanerWorkerThread(taskQueue, keepAliveTime, threads);
        workerThread.start();
        threads.add(workerThread);
        taskQueue.put(task);
    }
    public void execute(Runnable task) throws InterruptedException {
        if(isShutdown) { throw new IllegalStateException("CustomizedThreadPool has been shutdown"); }
        if(threads.size() < coreSize) { addWorkerThread(task); return; } // 如果线程数量<核心线程数, 则创建核心线程
        boolean isSuccess = taskQueue.offer(task);
        if(!isSuccess) {
            if(threads.size() < maxSize) { addWorkerThread(task); return; } // 如果队列添加失败, 且未达线程数上限, 则创建新线程
            rejectedExecutionHandler.rejectedExecution(task, this); // 如果队列添加失败, 且已达线程数上限, 则执行拒绝策略
        }
    }
    public void shutdown() {
        this.isShutdown = true;
        for(int i = 0; i < this.initSize; ++i) {
            this.threads.get(i).interrupt();
        }
    }
    public List<Runnable> shutdownNow() {
        this.isShutdown = true;

        List<Runnable> remainedTasks = new ArrayList<>();
        this.taskQueue.drainTo(remainedTasks);

        for(int i = 0; i < this.initSize; ++i) {
            this.threads.get(i).interrupt();
        }
        return remainedTasks;
    }
}
```

### 手写阻塞队列

```c++
class MyBlockingQueue<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    public MyBlockingQueue(int capacity) {
        this.capacity = capacity;
    }

    public void put(T element) throws InterruptedException {
        lock.lockInterruptibly(); // 提前加锁,防止多个put()产生竞态条件,同时put()超出容量
        try {
            while(queue.size() == capacity) { notFull.await(); }
            queue.add(element);
            notEmpty.signal();
        } finally {
            lock.unlock();
        }
    }

    public T take() throws InterruptedException {
        lock.lockInterruptibly(); // 提前加锁,防止多个take()产生静态条件,同时take()取空
        try {
            while(queue.size() == 0) { notEmpty.await(); }
            T item = queue.poll();
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

# §4 JVM

> OOM怎么办？
> 
> 1. JVM启动时使用参数`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=<DUMP路径>`。
> 2. JVM运行中`jmap -dump:format=b,file=<DUMP路径> <PID>`。

> 死锁怎么办？
> 
> `jstack <PID>`会自动检测死锁。

### 频繁Full GC怎么办？ 如何减少Full GC？
 
1. JVM启动时使用参数`-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:<GC日志路径>`
2. 使用GCViewer分析各代占用时间图，观察GC频率
3. 生成堆转储文件，查看异常代中的变量空间占用情况，定位变量的具体代码位置。

### 什么是TLAB？（面试鸭）

JVM会为每个线程分配一小块堆内存，称为TLAB（Thread Local Allocation Buffer），用于加速内存分配，避免多线程竞争堆内存的开销。每个线程优先从自己的TLAB中分配内存，当TLAB内存耗尽时，向Eden区申请一个新的TLAB，当分配的内存超过阈值时，直接在Eden区分配。

### 什么是PLAB？（面试鸭）

在G1中，每个GC线程都有一个PLAB（Promotion Local Allocation Buffer），在内部执行对象晋升操作，无需竞争老年代的内存空间，提高对象晋升到老年代的效率。

### 什么是常量池？（面试鸭）

常量池有两种：运行时常量池、字符串常量池。运行时常量池存储每个类或接口的常量信息，放到方法区/元空间；字符串常量池引入自JDK 7，存储字符串字面量，放到堆内存。常量池的优点在于减少创建重复对象，节省内存，提高效率。

### 什么是对外内存/直接内存？它与堆内存的区别是什么？（面试鸭）

堆外内存的特点：
1. 不受JVM堆内存大小的限制，通过`java.nio.ByteBuffer.allocateDirect()`直接向操作系统分配内存。
2. 可以绕过GC，通过手动调用`ByteBuffer.cleaner()`释放。
3. IO操作可以减少一次堆内存与本地内存之间的复制次数。

### 什么是JIT与AOT？（面试鸭）

JIT（即时编译，Just In Time）在运行时，将字节码编译成机器码。它重点优化多次执行和循环执行的代码，称为热点代码（Hotspot Code）。它使用到的技术有：方法内联、逃逸分析、循环展开等等。它有C1与C2两种类型，C1是用于客户端快速启动的轻量级优化，C2是用于服务器长期运行的重量级优化。

AOT（预编译，Ahead Of Time）在运行前的构建阶段，将字节码编译成机器码。优点：（1）减少运行时的编译开销，提高启动速度；（2）不需要JIT，减少JVM内存占用。缺点：（1）机器码依赖于特定平台；（2）无法利用运行时的动态信息进行深度优化，长期来看性能低于JIT。

### 什么是逃逸分析？（面试鸭）

逃逸分析用于分析对象是否会逃逸出当前方法或线程的作用范围。逃逸分析有两种类型——方法逃逸、线程逃逸。方法逃逸指的是一个对象在方法内创建，作为实参或返回值传递给其他方法；线程逃逸指的是一个对象被另一个线程访问，保存为静态变量或共享变量。JVM针对逃逸分析提供了三种优化——栈上分配、同步消除、标量替换。栈上分配指的是没有方法逃逸的对象，可以直接分配到栈上而不是堆上，减少内存分配和垃圾回收的开销；同步消除指的是没有线程逃逸的对象，可以移除不必要的同步锁以提升性能；标量替换指的是没有逃逸的对象，可以拆分为若干个基本类型标量，无需创建一个整体对象。

### 什么是三色标记算法？（面试鸭）

三色标记算法是一种并发的GC算法，用于CMS和G1。它将对象分成三种颜色：白色、灰色、黑色。白色对象指的是尚未被访问的对象，有可能是垃圾；灰色对象指的是已经被访问的，但是它引用的对象尚未被访问的对象；黑色对象指的是已经被访问的，且它引用的对象也已经被访问的对象。初始时所有对象均为白色，然后将GC Roots设置为灰色，遍历所有灰色对象，将它设置为黑色，它引用的对象设置为灰色，重复这个过程，最后清除所有白色对象。

三色标记算法的优点在于它延迟低，可以与主程序并发执行，实现实时GC。缺点是可能会出现漏标和多标的情况。例如给定一个场景：`黑色A->灰色B->白色C`，这时主线程运行，建立`A->C`，删除`A->B`与`B->C`，然后切到GC线程，此时`C`虽然被使用，但是永远为白色对象，因此会被清除，这就是漏标；B应该被清除，但它是灰色对象，所以不会被清除，这就是多标。

为了解决漏标问题，我们有两种方式：增量更新与SATB。增量更新利用写屏障，在黑色对象引用白色对象时将白色对象设置为灰色。SATB（Snapshot At The Beginning）利用写屏障，在灰色对象取消引用白色对象时将白色对象设置为灰色。

### Java对象是如何在JVM中存储的？（面试鸭）

对象存储在堆中，有三个部分：

- 对象头：（1）MarkWord：存储运行时数据，例如HashCode、GC标记、锁状态；（2）类型指针：指向对象的类的元数据，确定对象的类型；（3）数组长度，只有数组才有。
- 实例数据：存储对象的字段。
- 对齐填充：在对象末尾添加填充字节，使内存对齐（默认为8字节）。

### JVM中的哪些部分会导致OOM？（面试鸭）

| JVM部分      | OOM原因                                                                                       |
| ---------- | ------------------------------------------------------------------------------------------- |
| 虚拟机栈/本地方法栈 | 调用层次过深、无限递归                                                                                 |
| 堆          | 对象过多、内存泄漏                                                                                   |
| 方法区        | 在JDK 7中，方法区在永久代，内存大小是固定的，不能动态扩展，可能会OOM。在JDK 8中，方法区在元空间，使用本地内存，默认只受物理内存大小限制，也可以手动指定上限来触发OOM。 |

### 为什么JDK 8要移除永久代，引入元空间？（面试鸭）

1. 永久代的内存大小是固定的；元空间使用堆外内存，可以动态扩容。
2. 永久代的大部分对象寿命很长，GC回收效率低；元空间不受GC管理，避免了STW。

### JVM的Minor GC如何避免全堆扫描？（面试鸭）

JVM将老年代划分成若干个512B的卡片，将其映射为一个BitMap卡表。当老年代对象引用新生代对象时，通过写屏障标记为脏卡。Minor GC只扫描卡表中的脏卡。

### 介绍一下ZGC（面试鸭）

ZGC是Java 11引入的一款垃圾回收器，适用于大内存、低延迟的场景。JDK 17引入了分代ZGC。它有两个核心机制：染色指针和读屏障。
- 染色指针把对象的状态信息直接存放在64位地址的高4bit中，而不是对象头。因此在扫描引用的时候不需要访问对象本身，只需要看指针就行。
- ZGC用的是读屏障。当线程尝试读取一个对象引用时，会触发这个读屏障，检查染色指针的状态。如果发现对象已经被移动了，但是指针还没更新，就会自动修正这个指针指向新的地址，因此无需暂停就可以并发地移动对象。
ZGC流程的绝大部分阶段都是并发的，只有三个极短的阶段需要STW。
1. 初始标记(STW)：使用可达性分析算法标记引用关系。
2. 并发标记：遍历引用关系，使用染色指针进行标记状态信息。
3. 再标记(STW)：处理并发标记遗留的少量对象。
4. 并发转移准备：选择要清理的Region。
5. 初始转移(STW)：转移GC Roots直接关联的对象。
6. 并发转移：使用读屏障解决非GC Roots对象移动时的访问问题，通过并发缩短这个最耗时的阶段。
ZGC的缺点：
- 在并发转移阶段需要预留内存空间，分配给新对象，所以内存利用率较低。
- 每次读操作都会触发读屏障，会产生额外的开销（吞吐量损耗5%），只有在大内存场景才能体现出明显的优势。

# §5 计算机网络

被抛弃的问题：
- HTTP常见字段有哪些

### 介绍一下HTTP缓存

HTTP缓存有两种：强制缓存、协商缓存。前者优于后者。
- 强制缓存：浏览器主动使用缓存，HTTP状态码为`200 OK`。基于过期时间实现——响应头的`Cache-Control`（相对时间）/`Expires`（绝对时间），前者优于后者。
- 协商缓存：服务器要求浏览器使用缓存，HTTP状态码为`304 Not Modified`。基于文件——请求头的`If-None-Match`和响应头的`Etag`。基于过期时间实现——请求头的`If-Modified-Since`与响应头的`Last-Modified`。前者优于后者。

协商缓存基于过期时间实现的缺点：
- 即使`ETag`一致，`Last-Modified`也可能不同。
- `Last-Modified`的粒度是秒，而文件可能在一秒内发生多次更改。
- 有些服务器无法获取`Last-Modified`精确值。

HTTP缓存的步骤：
1. 浏览器第一次请求时，响应头可能携带`ETag`或`Last-Modified`。
2. 浏览器第二次请求时，优先使用强制缓存。
3. 如果强制缓存过期，且响应头携带`ETag`，则请求头携带`If-None-Match`，其值为`ETag`。服务器将其与自己的`ETag`比较，如果相等则返回`304 Not Modified`，不相等则返回`200 OK`，退回到第一次请求。
4. 如果强制缓存活期，且响应头携带`ETag`，则请求头携带`If-Modified-Since`，其值为`Last-Modified`。服务器将其与自己的`Last-Modified`比较，如果相等则返回`304 Not Modified`，不相等则返回`200 OK`，退回到第一次请求。

### 介绍一下HTTP1.1，它的优点是什么？

- 长连接。多个请求复用同一个TCP连接，避免了重复建立和断开连接的开销。解决了请求的队头阻塞问题，但是未解决响应的队头阻塞问题。
- 断点续传：



### 介绍一下HTTP3/QUIC，它的优点是什么？

- 头部压缩。从HTTP2的HPACK升级为HTTP3的QPACK，扩大了静态表的空间，用确认机制更新动态表。
- 简化了帧格式。HTTP2自带流标识符，HTTP3将其放到QUIC中，并且把数据长度改为变长编码。
- 彻底解决了队头阻塞问题。原本HTTP2但凡丢失一个TCP包，就会阻塞后续Stream的传输。HTTP3使用UDP解决了这一问题。
- 更快地建立连接。原本HTTP2至少需要TCP一二次握手+TLS四次握手，共计3个RTT；现在HTTP3仅需QUIC两次握手，共计1个RTT，后续再连接可以做到0个RTT。
- 支持连接迁移。原本HTTP2依赖于TCP的`(源IP, 源端口, 目标IP, 目标端口)`四元组唯一标记一个连接，切换网络时会断开重连；HTTP3通过QUIC的连接ID唯一标记一个连接，切换网络时无需重连。

# §6 操作系统

# §7 数据库

被抛弃的问题：
- InnoDB页目录结构
- `varchar(n)`中的`n`最大取值
- 行溢出后，MySQL是怎么处理的
- Buffer Pool空间默认值
- Buffer Pool刷盘触发时机，数据库性能频繁抖动需要调大Buffer Pool或RedoLog的空间
- Buffer Pool中的Change Buffer、自适应哈希索引，以及将这两者融入SQL的查询和更新操作步骤
- InnoDB、MyISAM、Memory的区别

## NoSQL

### 什么是LSM树？为什么NoSQL使用LSM树，而非B+树？

LSM树（Log Structured Merge Tree）是一种层级数据结构。第一层是平衡二叉树实现的Memtable，超过一定尺寸后写入到第二层的一个不可变的有序字符串表SSTable。更新操作会写入到最新的SSTable，删除操作会写入一个墓碑标记到最新的SSTable。后台线程会对上一层的SSTable做合并排序，得到下一层的SSTable。查找操作会从顶层开始依次查找Memtable和所有的SSTable。

B+树的读取效率高，写入效率低，因为可能要更新树上路径的所有节点，造成大量随机IO。
LSM树的读取效率低，写入效率高，因为所有的IO操作都是顺序写入。

### 什么是FTI？它和B树的区别是什么？

Factorial Tree Index是B树的改进版本，在每个节点引入了缓冲区。每次插入的时候都会写入缓冲区，如果缓冲区满了就下推，因此把若干次随机小写入变成了一次顺序大写入，避免B树每次插入都要进行$\log n$次磁盘IO。

### MongoDB的扩展性体现在哪些层面？

1. Replica：主从同步，读写分离，故障转移
2. Shard：分库分表
3. Balance：负载均衡，自动触发重分配，保证Shard负载均衡

## ElasticSearch

### 什么是倒排索引？MySQL的Full-text索引也是基于倒排索引实现的，为什么ElasticSearch更快？

正排索引是通过ID查找文档内容，倒排索引是把文档通过分词器拆成若干个关键词，通过关键词查找ID。

MySQL的联合索引必须要遵循最左匹配原则，但是业务前端传来的复杂的查询条件不一定能满足。ElasticSearch的策略是，针对每一个查询条件都访问对应的倒排索引，最后取交集。

## MySQL

### 表空间文件（`*.ibd`）的结构是什么？MySQL是如何存放`NULL`值的？MySQL如何知道`varchar`字段的实际长度？介绍`Compact`行格式

表空间文件（`*.ibd`）的结构——行、页、区、段。
- 行。有四种行格式：`Redundant`（弃用）、`Compact`（旧版本默认）、`Dynamic`（新版本默认）、`Compressed`。
- 页：`16KB`，储存连续的行，对应B+树的节点。InnoDB读写的基本单位。
- 区：`1MB`，储存B+树叶子节点构成的双向链表的相邻节点。
- 段：储存B+树的叶子节点（索引段）、非叶子节点（数据段）、历史版本链（回滚段）。

`Compact`在真实数据之前，额外记录三个信息：
- **变长字段长度列表**：可选，逆序存放。维护变长字段`varchar`的长度。
- **NULL值列表**：可选，逆序存放。给列维护一个`char[]`作为`bitset`，`true`表示字段值为`NULL`。
- **记录头信息**：
	- `delete_mask`：当前行是否已删除。
	- `next_record`：**逆序存放的原因**是记录头信息的`next_record`指向记录头信息和真实数据的分界线，向左读就是记录头信息，向右读就是真实数据，代码编写很方便。
	- `record_type`：B+树的非叶子节点/最小叶子节点/最大叶子节点。

### 深分页问题是怎么产生的？如何解决深分页？

`LIMIT x, y`会从InnoDB中获取`x+y`条数据，Server会抛弃前`x`条数据。

- `SELECT ... LIMIT x, y`减少查找的字段，避免拷贝完整数据
- 使用游标查询，只支持上一页/下一页的瀑布流
- 用ElasticSearch，仍然无法完全解决

### `RedoLog`/`BinLog`什么时候刷盘

`RedoLog`：
1. MySQL正常关闭。
2. InnoDB后台线程每隔`1`秒。
3. `redo log buffer`写入量超过一半的内存空间。
4. 事务提交时，由`innodb_flush_log_at_trx_commit`控制——
	- `innodb_flush_log_at_trx_commit = 0`：不触发刷盘，写入性能高，MySQL崩溃会数据丢失。
	- `innodb_flush_log_at_trx_commit = 1`：每次都触发刷盘，写入性能低，不会数据丢失。
	- `innodb_flush_log_at_trx_commit = 2`：每次都写入内核Page Cache，写入性能适中，OS崩溃会数据丢失。
InnoDB会维护两个`redo log`文件，共同组成一个环形队列，做**循环写**。当队列满时，阻塞一切更新操作。

`BinLog`：
1. 事务提交时，把`BinLog`写入`binlog cache`，由`sync_binlog`控制——
	- `sync_binlog = 0`：每次都写入内核Page Cache。
	- `sync_binlog = n>=1`：积累`n`个事务后才刷盘。

### MySQL主从复制有哪些模型？

- 同步复制：在一个事务提交后，等待所有子节点主从同步成功之后，才返回响应结果。安全性最好，性能差，存在单点故障。
- 异步复制（默认）：在一个事务提交后，立刻返回响应结果。主库崩溃会导致数据丢失。
- 半同步复制：在一个事务提交后，等待一部分子节点主从同步成功之后，才返回相应结果。兼顾安全性和性能。

### 两阶段提交的缺点是什么？什么是组提交？如何降低MySQL的硬盘IO负载？

- 硬盘IO频繁：`RedoLog`和`BinLog`都要刷盘。
- 锁竞争激烈：为了保证多事务的情况下，`RedoLog`与`BinLog`的提交顺序一致，需要让每个事务竞争同一把锁。

MySQL引入了`BinLog`和`RedoLog`的组提交机制，把多个事务打包成一个组批量刷盘，减小了锁的粒度。现在二阶段变成了四阶段——`prepare`阶段、`flush`阶段（写入Page Cache）、`sync`阶段（刷盘）、`commit`阶段。

- `innodb_flush_log_at_trx_commit = 2`：每次都写入内核Page Cache，OS崩溃会数据丢失。
- `sync_binlog = 较大值(>=100)`，OS崩溃会数据丢失。
- `binlog_group_commit_sync_delay = 较大值`、`binlog_group_commit_sync_no_delay_count = 较大值`，让组提交积累更多事务/等待更茶馆时间后才刷盘。

### 如何避免`UPDATE`语句给全表加锁？

当`UPDATE`语句的`WHERE`条件没有命中索引时，它会给全表中的每一行加临键锁，等价于给全表加锁。只有当事务提交后才会释放。

解决方法：
1. 设置`sql_safe_updates = 1`。它会要求`UPDATE`语句满足任意条件：使用`where`且命中索引；使用`limit`；使用`where`和`limit`。会要求`DELETE`语句使用`where`和`limit`。
2. 为了保证`where`一定会命中索引，可以使用`force index`语句。

### 为什么X型间隙锁可以共存？

因为间隙锁是为了阻塞插入和删除，所以能共存。

### MySQL可重复读隔离级别如何彻底解决幻读？

MySQL的可重复读隔离级别可以很大程度上避免幻读：
1. 快照读：通过MVCC避免幻读
2. 当前读：通过临键锁避免幻读

但是有两种例外的幻读情况：
1. 快照读：`A快照读 -> B插入 -> A更新 -> A快照读`，两次`A快照读`的结果不一样。
2. 当前读：`A快照读 -> B插入 -> A当前读`，`A快照读`与`A当前读`的结果不一样。

解决方法：开启事务后，马上执行当前读（`SELECT ... FOR UPDATE`），给二级索引加上临键锁，避免其他事务**插入**记录；给主键索引加上行锁，避免其他事务**删除**记录。

### 对于(非)唯一索引等值查询/范围查询，会加哪些行级锁？

`[TODO]: 结合小林Coding具体例子来分析`

都会在主键索引上加临键锁。如果查询的是二级索引，则还要在二级索引上加临键锁（唯一索引）/行锁（非唯一索引）。

唯一索引等值查询：
- 如果查询结果存在，则临键锁退化成行锁。
	因为仅靠行锁就能解决幻读问题，主键唯一性导致不能插入，行锁导致不能删除。
- 如果查询结果不存在，则临键锁退化成间隙锁。
	因为仅靠间隙锁就能解决幻读问题，因为插入/删除行锁对应的行锁不会影响当前查询结果。

唯一索引范围查询：
- 如果`>=`的等值查询结果存在，则临键锁退化成行锁。
- 如果`<=`或`<`的等值查询结果存在，则临键锁退化成间隙锁。
- 如果`<`的等值查询结果不存在，则临键锁退化成间隙锁。

非唯一索引等值查询：
- ？？？？？？？？？？？？？？？

### `INSERT`是怎么加锁的？为什么MySQL能实现高并发`INSERT`？这样做有什么问题？

`INSERT`被阻塞的场景：
1. 插入意向锁与间隙锁互斥，需要避免幻读。
2. `INSERT`的条目已存在，发生唯一索引冲突。

**`INSERT`本身不会生成间隙锁，生成的是隐式锁**：
1. 通过轻量级的`AUTO-INC`锁，获取自增主键，然后立即释放，而不是等到`INSERT`执行完毕后/事务结束后才释放。
	- `innodb_autoinc_lock_mode = 0`：`INSERT / INSERT SELECT`执行完毕才释放
	- `innodb_autoinc_lock_mode = 1`：`INSERT`获取自增主键后立即释放，`INSERT SELECT`执行完毕才释放
	- `innodb_autoinc_lock_mode = 2`：`INSERT / INSERT SELECT`获取自增主键后立即释放
2. 通过插入意向锁（一种特殊的间隙锁，只用于并发插入），只关注自己持有的唯一索引能不能插入。插入意向锁之间互不阻塞。
3. 通过隐式锁，防止两个事务同时插入同一行。
	1. 事务B会检查这个行是否存在，如果存在，则获取它的`trx_id`字段，帮另一个未提交的事务A生成X型行锁，转换成显式锁。
	2. 事务B会尝试获取这个行的S型行锁，如果存在二级索引还要获取二级索引的临键锁。然后被显式锁阻塞。

`innodb_autoinc_lock_mode = 2`，且BinLog格式为`statement`时，会造成主从同步的数据不一致。例如两个事务同时抢占`AUTO-INC`锁，每条记录分配的主键可能不一样，无法保证执行结果一致性。所以需要把BinLog格式设置为`row`。

### 解释MySQL死锁产生的原因，以及如何避免？

事务A与B都执行：
```sql
SELECT ... FROM 表 WHERE id = 2 FOR UPDATE;
INSERT INTO 表 (id) VALUES (3或4);
```
两者可能会同时执行`当前读`，同时加上间隙锁（间隙锁不互斥）。然后同时执行`INSERT`，都在等对方释放间隙锁，才能获取插入意向锁（一种特殊的间隙锁，只用于并发插入），导致死锁。

避免死锁：
- 设置等待锁的超时时间`innodb_lock_wait_timeout`，超时之后自动回滚。
- 开启主动死锁检测`innodb_deadlock_detect = on`，主动回滚任意一个事务。
- 业务中设置幂等键作为唯一索引，避免重复插入时竞争同一个资源导致死锁。

### 如何为`SELECT ... WHERE status = 1 ORDER BY create_time`建索引？

建立`(status, create_time)`联合索引，避免对`create_time`进行文件排序。

### 什么时候不需要创建索引？

- 在`SELECT ... WHERE ... GROUP BY ... ORDER BY ...`语句中未使用的字段
- 区分度太低的字段
- 表行数太少
- 经常更新的字段（例如余额）

### 为什么索引推荐使用`NOT NULL`？

1. `NULL`导致选择索引时难以优化，统计和计算更复杂。
2. `NULL`依然会至少占用`1 byte`用于`NULL`值列表。

### Buffer Pool是如何管理页的？Buffer Pool为什么没使用原始的LRU算法？

Buffer Pool管理页策略：
- 空闲页：未被使用的页，由Free链表串在一起。
- 干净页：已被使用、未经修改的页，由LRU链表串在一起。
- 脏页：已被使用、已被修改的页，由Flush链表串在一起。

Buffer Pool对原始LRU算法的改进：
- 预读失效：对于少数不符合空间局部性原理的情况，相邻页会长期占用Buffer Pool。于是将LRU链表划分成前后的`young`/`old`区域，把所有页插入到`old`区域，让它尽快被淘汰。
- Buffer Pool污染：对于查询结果集特别大的读取语句，大量页会从`old`区域移动到`young`区域，从而淘汰热点数据。于是判断这个页的本次读取与第一次读取的时间间隔，超过阈值才从`old`区域移动到`young`区域。

### MySQL中的数据排序是如何实现的？（面试鸭）

如果排序字段命中索引，就使用索引排序，因为索引有序所以效率最高。如果没有命中，就使用文件排序，按照能否放入`sort_buffer`（也就是是否小于等于`sort_buffer_size`）分为内存排序和磁盘归并排序，按照内存排序的数据长度是否小于等于`max_length_for_sort_data = 4096B`分为内存单路排序和内存双路排序，其中内存双路排序只把主键和排序字段值放入`sort_buffer`后进行回表。

### 介绍MySQL批量数据入库（面试鸭）

在`INSERT INTO ... VALUES (),(),()`后面拼接多条数据，可以手动设置JDBC的`rewriteBatchedStatements = true`来开启。优点：减少网络传输、解析SQL、写入日志的开销。缺点：一条数据插入失败会导致所有数据插入回滚，而且会降低查询缓存的命中率。

### `count(1)/count(*)/count(索引字段)/count(普通字段)`的区别是什么？ 如何提高`count()`效率？

- `count(1)/count(*)`：统计表中有多少行，不会读取任何字段的值。优先选择`key_len`最小的索引（即二级索引）。
- `count(索引字段)`：统计有多少行非`NULL`的索引字段。优先选择`key_len`最小的索引（即二级索引）。
- `count(普通字段)`：统计有多少行非`NULL`的普通字段。全表扫描，效率很慢。

提高`count()`效率：
1. `count(普通字段)`加二级索引。
2. 使用`EXPLAIN`查看扫描行数`rows`，作为近似值。
3. 业务上开一张新表，维护计数值。



### 什么是深分页问题？如何解决？（面试鸭）

深分页指的是`LIMIT X, Y`中的`X`特别大的场景，MySQL只能做到“扫描后丢弃”。如果排序字段有索引，那么会从B+树的双向链表头部向后遍历`X`次；如果排序字段没有索引，那么会进行文件排序。两种情况的开销都很大。

1. 使用子查询或JOIN，利用`WHERE`二级索引数据量小的特点获取主键范围，再根据这个主键范围进行游标查询
2. 改写业务逻辑为连续查询，下一次的主键范围由上一次的主键最大值给定，进行游标查询。优点：保证数据一致性，不受分页期间数据增删影响
3. 搜索引擎，例如ElasticSearch（也有深分页问题，不了解就别说）

### 什么是视图？（面试鸭）

视图是一个虚拟表，它不存储实际数据，而是通过其它表的数据来生成。视图可以简化复杂查询，减少代码冗余，限制访问某些数据以增加安全性。

### 存储金额应该使用什么数据类型？（面试鸭）

1. MySQL的`bigint`→Java的`long`：存储的精度是固定的
2. MySQL的`decimal`→Java的`BigDecimal`：支持高精度定点数运算，时间空间开销大

### `AUTO_INCREMENT`到达最大值时会发生什么？（面试鸭）

下一次申请自增ID得到的值不变，会触发`DUPLICATE ENTRY ... FOR KEY ...`错误。

### 什么是索引下推？（面试鸭）

将命中二级索引的查询条件下推到存储引擎层进行过滤，从而减少读取到的数据行数量，减少回表次数。

### 三层B+树能存储多少行数据？（面试鸭）

InnoDB的数据页大小由`innodb_page_size`决定，默认为`16KB`。
第一层：假设每个指针`6B`+`bigint`索引`8B`，于是能存放`16KB/14B ≈ 1170`个索引。
第二层：同理能存放`1170`个索引。
第三层：假设每条记录占`1KB`，一个数据页能存储`16`条记录。
于是三层`B+`树能存储`1170 × 1170 × 16 ≈ 两千万+`条数据。

### 二级索引有MVCC快照吗？（面试鸭）

没有。二级索引不包含`transaction_id`和`roll_pointer`，但是包含最后修改当前索引页的事务ID`page_max_trx_id`。如果当前事务ID大于`page_max_trx_id`则判定可见，如果当前事务ID小于等于`page_max_trx_id`或标记为已删除，则覆盖索引失效，需要回表通过前面的流程来判定是否可见。

### `VARCHAR(10)`和`VARCHAR(100)`的区别是什么？（面试鸭）

存储的字符串长度最大值不一样。存储相同字符串时占用的存储空间一样，但是在查询时分配的内存块大小不一样。

### 什么是存储过程？为什么不推荐使用？（面试鸭）

存储过程是一段预编译的SQL代码，用于封装一组特定的业务操作。
1. 可移植性差，依赖于SQL方言。
2. 调试困难，没有设置端点、逐步调试之类的调试方法。
3. 维护复杂，需要同时维护业务代码和存储过程代码。

### 如何避免MySQL单点故障？（面试鸭）

1. 主备架构：主节点负责读写；备节点负责同步，若主节点宕机则自己成为主节点。
2. 主从架构（**常用**）：主节点负责写，从节点负责读。
3. 主主架构：所有节点均负责读写，会产生条件竞争，所以不常用。

### 如何实现MySQL读写分离？（面试鸭）

使用一个中间的代理层来分离读写请求。可以自行实现，也可以使用现成的中间件（例如MySQL-Proxy、ShardingSphere）。

### 为什么不能用MySQL存储文件？（面试鸭）

MySQL是关系型数据库，设计的初衷是存储结构化数据，而不是存储二进制文件。因为会（1）增加表的大小；（2）降低查询效率。应该使用文件系统（HDFS、S3等）或对象存储服务OSS。

### 如何实现数据库的不停服迁移？（面试鸭）

1. 改造业务代码，设置一个双写开关，用于控制是否同步写入新库。
2. 将新数据库设置为旧数据库的从库，或者使用Flick CDC，先全量同步，再增量同步。
3. 在业务低峰期，保证主从数据一致的时候，同时关闭主从同步、打开双写开关，写一个定时任务抽样核对是否一致。
4. 进行灰度切流，逐步增加抛弃旧数据库的比例。
5. 关闭双写，从此只写入新数据库，完成迁移。

### 为什么要用小表JOIN大表？

1. 按照JOIN的前后顺序，时间复杂度可能为$O(n\log m)$与$O(m\log n)$，肯定希望大表的查询开销被索引降到$O(\log)$。
2. 小表可以一次性加载到内存中。

### 相比于Oracle，MySQL的优势有哪些？（面试鸭）

1. MySQL开源免费，文档资源丰富，社区支持完善。
2. MySQL适用于互联网行业的中小型业务，轻量且占用资源少。Oracle面向传统行业的大型业务，例如运输、制造、金融行业。

### 如何实现数据库的迁移？

有两种方案：双写、级联同步。
- **双写**：通用方案。优点是由于始终存在双写，因此可以随时回滚。缺点是时间周期长，需要改造业务。
	1. 将原库配置为主节点，新库配置为从节点，走BinLog同步。
	2. 改造业务代码，同时写入原库和新库，同时记录新库写入失败的日志，供后续补写。
	3. 抽取部分数据，检验原库和新库的数据一致性。
	4. 灰度切换，逐步增加新库的流量比例，直到达到`100%`为止。
- 级联同步：适用于迁移到云数据库，主要为了防止云环境和本地机房环境不一致，于是引入了本地机房的备库。优点是不需要改造业务。缺点是需要在业务低峰期牺牲可用性。
	1. 将原库配置为主节点，云库配置为从节点，走BinLog同步。
	2. 将云库配置为主节点，备库配置为从节点，走BinLog同步。
	3. 当原库、云库、备库三者数据一致时，将读流量切换到云库，然后在业务低峰期暂停写入，将写流量切换到云库，恢复写入。
	4. 如果需要回滚，同样将读流量切换到备库，然后在业务低峰期暂停写入，将写流量切换到备库，恢复写入。

# §8 Redis

被抛弃的问题：
- 介绍Redis集群模式使用的通信协议Gossip（小林Coding）
- 为什么Redis集群模式的哈希槽是16384？（小林Coding）

### Memcached与Redis的区别是什么？

Memcached只支持最基本的数据存储，而Redis支持更多的高级功能，例如高级数据结构、Lua脚本事务、AOF+RDB持久化、分布式部署。

### 介绍Redis的`String`数据类型

`String`使用的数据结构是简单动态字符串（SDS），包含四部分——剩余空间长度`free`、字符串长度`len`、SDS类型`flags`、字符数组`buf[]`，最大可达`512MB`。

相比于C语言的字符串，SDS的优点是——可以保存二进制数据、获取字符串长度的时间复杂度是$O(1)$，避免了拼接字符串的缓冲区溢出问题。

`String`使用三种编码：
- `int`：如果`String`是一个`long`范围内的整数，则直接存到`(long*) buf`。
- `embstr`：如果`String`长度较短，则通过一次`malloc()`同时分配`RedisObject`与`SDS`。缺点是只能作为只读字符串，如果要更改则会先从`embstr`转换为`raw`。
- `raw`：如果`String`长度较长，则通过两次`malloc()`分别分配`RedisObject`与`SDS`。

### 介绍Redis的`List`数据类型

`List`使用的数据结构是`QuickList`。`QuickList`是压缩列表+双向链表的折中版本，每个双向链表的节点存储一个压缩列表，从而控制压缩列表连锁更新的影响范围。

压缩列表本质上是一个`char[]`，通过编码字段将不同长度的元素排在一起。每个元素包含一个`prevlen`字段表示前一个元素占用的空间，用于实现逆序遍历。但是元素扩容时会可能导致后续的元素都要重新为`prevlen`字段扩容，导致连锁更新。

### 介绍Redis的`Hash`数据类型

`Hash`使用的数据结构是`ListPack`（元素数量`<512`且元素长度`<64byte`）或哈希表。

`ListPack`为了避免`QuickList`的连锁更新问题，不再使用`prevlen`字段表示前一个元素占用的空间，而是使用`len`字段表示当前元素占用的空间。下一个元素只需读取自己指针起点的前一个字节，就依然能实现逆序遍历。

`Hash`使用拉链法解决哈希冲突。如果哈希冲突过多则会通过渐进式Rehash进行扩容。Redis事先准备了两个哈希表指针：
1. 扩容时给第2个哈希表分配两倍的空间
2. 每次针对第1个哈希表的条目做增删改查时，都会移动到第2个哈希表中。
3. 随着处理请求的增多，最终会在某一时刻全部清空第1个哈希表，从而完成Rehash操作
优点：可以把大量的数据移动操作，平摊到多次请求进行处理，避免了阻塞的问题。

令$负载因子=\displaystyle\frac{哈希表保存的键值对数量}{哈希表大小}$，则触发渐进式Rehash的条件有两个：
- 负载因子`>=1`，且没在执行AOF或RDB。
- 负载因子`>=5`。

### 介绍Redis的`Set`数据类型

`Set`使用的数据结构是整数集合（元素数量`<512`）或哈希表（元素数量`>=512`）。

整数集合本质上是一个`char[]`，可以根据存储元素的最大值动态升级成`int8_t`/`int16_t`/`int32_t`/`int64_t`。缺点是只能升级，不能降级。

### 介绍Redis的`Zset`数据类型

`Zset`使用的数据结构是`ListPack`（元素数量`<128`且每个值`<64Byte`）或跳表。

跳表是一种多层的有序链表。每个跳表节点都有一个层级数量，表示含有多少个`next`指针，层级越高的`next`指针跳跃距离越长。增删改查都是从高层指针向低层指针依次做二分查找。最好情况下相邻两层节点的数量比例为`2:1`能达到$O(\log n)$的时间复杂度，最坏情况下退化成链表$O(n)$的时间复杂度。为了保证这个数量比例，我们让新创建的跳表节点层级数量符合$p=0.25$的几何分布且`<=64`。

### Redis是单线程的吗？为什么Redis 6.0之后变成了多线程？

Redis的单线程指的是：`epoll()`接收请求→解析请求→执行读写操作->发送响应的过程，是单线程的。

Redis会默认开启六个子线程：
- `bio_close_file`线程：关闭文件
- `bio_aof_fsync`线程：AOF刷盘
- `bio_lazy_free`线程：异步地执行`unlink`等删除命令
- `io_thd_1/2/3`线程：分担网络IO压力

Redis 6.0以后，网络IO部分改成了多线程，因为随着硬件性能的提升，Redis的性能瓶颈有时会出现在网络IO的处理上。

### 什么是AOF重写机制？

为了防止AOF文件过大，Redis会通过AOF重写机制来压缩AOF文件。

1. 主线程调用`fork()`复制一份页表给子线程，并且标记为只读。子线程对每个键值对都只保存一条`SET`命令来压缩AOF文件。
2. 主线程通过CoW实现并发写入，每次写入的时候都会触发写保护中断函数，在这里完成写入操作，并追加写入到AOF缓冲区与AOF重写缓冲区。
3. 子线程完成AOF重写后，主线程会将AOF重写缓冲区的数据追加写入到新AOF文件，保证数据一致性。
4. 主线程用新的AOF文件覆盖原有的AOF文件，而不是直接复用原有的AOF文件，否则如果AOF重写失败就会污染AOF文件。

### RDB是如何做到主线程写入与子线程Dump互不影响的？CoW会存在什么问题？

使用了写时复制（Copy on Write，CoW）。初始时子线程复制了主线程的页表，共享同一片内存，只有写入时才会新复制一份。如果写入比较频繁，那么极端情况下内存占用会飙升至原来的两倍，因此需要监控内存占用情况。

### 什么是Redis混合持久化？如何既能实现AOF的不丢数据，又能实现RDB的快速恢复？

使用Redis混合持久化。子线程将RDB写入AOF文件前半部分，主线程将更新命令写入缓冲区，等待子线程执行完毕后追加到AOF文件的后半部分。于是AOF文件的前半部分是RDB的全量数据，后半部分是AOF的增量数据。

### Redis的过期删除策略有哪些？

过期删除策略有三种：定时删除、惰性删除、定期删除。Redis使用的是后两者。

- 定时删除：设置Key的过期时间时，同步创建一个删除Key的定时事件。优点是可以保证Key尽快删除，释放内存。缺点是Key很多时会占用CPU，降低吞吐量。
- 惰性删除：每次访问Key时，先检查Key是否过期，如果过期才删除。优点是可以将删除成本均摊到每次查询中，减少CPU的占用。缺点是会浪费内存空间，如果一直不访问则会造成内存泄漏。
- 定期删除：每隔一段时间随机取出一批Key判断是否过期，如果过期才删除；如果发现抽检的`>=25%`的Key均过期，那么就循环这一过程，直到比例`<25%`或执行总耗时`>25ms`为止。优点是减少CPU的占用、也不会浪费内存空间，在定时删除与惰性删除中取得了平衡点。缺点是难以确定时间间隔，容易偏向之前两种策略的极端。

### Redis如何实现高可用高性能的分布式锁？

针对单Redis实例：
- 加锁：使用`SET NX`加锁，Key表示细粒度资源，Value表示客户端ID。需要先比较Value再加锁，用Lua脚本保证原子性。
- 加锁失败的策略：
	- 循环轮询——每隔一段时间就重试一次，缺点是时间不容易确定、CPU空转开销大
	- 监听事件——监听锁的释放事件，必须保证检测锁与监听事件是原子化操作，防止错过释放事件陷入永久等待
- 锁过期：使用`SET EX`加锁，防止客户端宕机导致无法释放锁。
- 锁续约：客户端启动子线程作为看门狗（WatchDog）续约锁。
- 锁续约失败的策略：
	- 每执行一步操作就检查是否仍然持有锁，如果锁续约失败则立即中断业务并回滚事务、抛出异常。
	- 假设锁续约失败是小概率事件，继续执行。缺点是风险更大。
- 释放锁：需要先比较Value再释放锁，用Lua脚本保证原子性。

针对多Redis实例：
- RedLock：依次尝试给$N$个实例加锁/解锁，设置较小的加锁超时阈值，直到超过半数实例加锁成功为止，锁的有效时间要扣除加锁时间。

性能优化：
- Singleflight模式：每个客户端只派出一个线程去竞争Redis分布式锁，减少竞争压力。
- 本地锁交接：将线程持有的分布式锁直接交给另一个线程，节省网络开销。引入了本地状态，模糊了一致性边界，极端情况下宕机会导致锁泄漏，只能依靠锁过期自动释放。
- 数据库乐观锁：结合版本号竞争更新，需要控制MySQL并发数量，减少竞争压力。
- 一致性哈希做负载均衡：映射到唯一的Redis实例，问题从分布式退化为单机。

### Redis的缓存更新策略有哪些？

旁路缓存策略（Cache Aside）、读穿/写穿策略（Read/Write Through）、写回策略（Write Back）。实际开发中只能使用旁路缓存策略。
- 旁路缓存策略（Cache Aside）：读取时如果缓存未命中则先读取数据库，然后回写缓存；写入时先更新数据库，再删除缓存。
	- 写入时必须先更新数据库，再删除缓存，否则会导致数据不一致——写线程删除缓存，读线程缓存未命中，读线程读取数据库旧值，读线程回写缓存旧值，写线程写入数据库新值，导致缓存与数据库发生数据不一致。有一种玄学的方法是延迟双删，写线程结束后睡眠一段时间再次删除缓存，从而删除读线程写入的缓存旧值，但是睡眠时间无法准确评估。
	- 写入时必须删除缓存，而不是更新缓存，否则会导致数据不一致——写A线程更新数据库，写B线程更新数据库，写B线程更新缓存，写A线程更新缓存，导致缓存与数据库发生数据不一致。
	- 适合读多写少的场景。如果要提高缓存命中率，要么更新缓存前使用分布式锁（1个线程查数据库，n-1个线程命中缓存），要么让缓存尽快过期。
- 读穿/写穿策略（Read/Write Through）：读取时如何缓存未命中则先读取数据库，然后回写缓存；写入时先更新缓存，再更新数据库，如果缓存未命中则直接更新数据库。
	- 应用程序只和缓存交互，缓存只和数据库交互。
	- 无法用于Java开发，因为Redis天生无法直接与数据库交互。
- 写回策略（Write Back）：读取时如果命中缓存则直接返回，如果未命中则随机选择一个缓存槽用于替换，当前如果缓存槽有脏标记，则先写入数据库，然后读取数据库并写入缓存，最后撤销脏标记。写入时只更新缓存，打上脏标记，由后台线程异步写入数据库。
	- 不能保证强一致性，可能造成数据丢失。
	- 适合写多的场景，例如CPU缓存。

### Redis与数据库如何保证数据一致性？

使用旁路缓存策略（Cache Aside）。如果第二步的删除缓存失败，则可以：

- 消息队列重试机制：将删除缓存的操作发送到消息队列，由消息队列保证重试。缺点是会入侵业务代码。
- 订阅MySQL binlog：使用Canal订阅第一步的更新数据库事件，发送到消息队列，由消费者删除缓存。缺点是引入更多组件，对团队的运维能力要求较高。

### 介绍一下Redis的主从、哨兵、集群模式的优缺点

主从：高可用、读写分离。无法自动故障转移。
哨兵：自动故障转移。
集群：（见小林Coding）

### 在Redis主从模式中，如何判断Redis某个节点是否正常工作？

Redis使用Gossip协议的`ping-pong`心跳机制进行检测。主节点向从节点发送`ping`命令确认从节点是否存活，从节点发送`pong`命令返回自己的复制偏移量。

### 在Redis主从模式中，如何淘汰过期的键值对？

主节点向从节点模拟发送一条`DEL`命令。

### 在Redis主从模式中，如何保证数据的一致性？

主从的数据同步是一个异步的过程，因此只能保证最终一致性。
- 尽量保证网络连接的质量，加快数据同步。
- 监控Redis的数据同步进度，如果小于阈值则禁止读取从节点。

### 在Redis主从模式中，如何避免主从切换导致的数据丢失？

主从的数据同步是一个异步的过程，因此无法避免数据丢失。
如果主节点发现同步延迟高于阈值，或从节点短时间内大量下线，则可以牺牲可用性，拒绝一切写入操作，从而减少数据丢失量。这需要程序FailBack降级到本地缓存或MQ。

### 在Redis的主从模式中，如何避免集群脑裂？

- `min-slaves-to-write`：主节点必须至少与多少个从节点连接，才允许写入。
- `min-slaves-max-lag`：主从同步的延迟必须小于等于多少秒，才允许写入。

启用`min-slaves-to-write = 1`，让哨兵的`down-after-milliseconds`大于主库的`min_slaves_max_lag`。当主库发生网络波动时，主库首先拒绝写入，然后哨兵执行主从切换。

### 在Redis集群模式中，客户端如何知道自己应该访问哪个切片？如果实例上没有对应的数据会发生什么？

客户端计算Key的`crc16()%16384`，向对应的Redis实例发送请求。

Redis实例检查自己是否负责这个哈希槽，如果不负责则返回`MOVED`重定向；如果负责这个哈希槽就检查是否持有这个键值对，如果持有则直接返回，如果未持有则检查该哈希槽是否正在迁出，如果没有则返回`NULL`值，如果正在迁出则返回`ASK`重定向，客户端向另一个实例发送`ASKING`后发送`GET`，重复这个过程。

# §9 消息队列

## Kafka

### Kafka的消费者与分区的关系是什么？分配策略有哪些？

消费者与分区的关系：
- 在同一个消费者组内，一个`Partition`只能由一个消费者处理。
- 在不同的消费者组间，一个`Partition`可以被多个消费者共享。

分配策略：
- `RangeAssignor`：对于单个Topic，每个消费者分配$\displaystyle\frac{\mathrm{\#分区}}{\mathrm{\#消费者}}$个Partition，若不能整除则优先分配到前面的消费者。对于多个Topic容易导致负载不均衡。
- `RoundRobinAssignor`：轮询分配，像发牌一样分配Partition。分配非常均匀，但是要求消费组中的所有消费者必须订阅共同的Topic。
- `StickyAssignor`：分区迁移时，优先均匀分配Partition，然后尽量保证分配方案不发生变动，避免不必要的分区迁移开销。
- `CooperativeStickyAssignor`：在`StickyAssignor`的基础上，减少STW的范围，允许同时消费不发生变动的分区。

### Kafka如何做到分区内有序？

每个Partition都维护了一个`offset`值，按消息的发送顺序单调递增，通过`offset`保证有序性。

### Kafka如何管理副本？

- AR（All Replica）：所有副本
- ISR（In-Sync Replica）：与Leader Replica保持同步的副本
- OSR（Out-of-Sync Replica）：与Leader Replica同步滞后的副本

### Kafka如何实现负载均衡？存在哪些问题？

Kafka通过主写主读的分区实现了负责均衡。每个Broker都有生产者写入消息，都有消费者读取消息，保证每个Broker的读写负载一致。

负载均衡失效场景：
1. Broker分配的Partition数量不平均。
2. Leader Replica发生重分配，导致生产者写入的Partition不平均、消费者读取的Partition不平均。

### Kafka控制器的作用是什么？如何选举？

一个Kafka集群的Broker中，有且仅有一个Broker称为控制器。
作用：
1. 某个Partition的Leader副本宕机时，选举新的Leader副本。
2. 某个Partition的ISR集合发生变化时，通知Broker更新元数据
3. 某个Topic的Partition数量发生变化时，负责Partition重分配。

选举过程：使用ZooKeeper的分布式锁，抢占`brokerid`成为控制器，使用`controller_epoch`作为版本号做CAS乐观锁。

# §10 Spring

### `@Autowired`与`@Resource`的区别是什么？

- 来源不同。`@Autowired`是Spring提供的注解，`@Resource`是Java EE提供的注解。
- 注入方式不同：`@Autowired`默认通过类型（`byType`）注入。`@Resource`默认通过名称（`byName`）注入，如果未指定名称才会默认通过类型注入。

# §11 分布式

### 实现分布式事务。例如创建订单与扣减库存，如果创建订单后MQ宕机，无法发送消息来扣减库存，应该怎么办？

> 使用本地消息表。
> 1. 创建订单的事务提交时，订单状态为`NEW`，发送MQ`库存-topic`和本地消息表的`NEW`。这时的MQ可能宕机。
> 2. 扣减库存监听`库存-topic`，事务提交时，发送MQ`库存结果-topic`的`SUCCESS`或`FAILED`。
> 3. 消息恢复系统一方面监听MQ`库存结果-topic`，发送更改本地消息表的订单状态为`CONFIRMED`/`FAILED`，另一方面用定时任务取出本地消息表中的`FAILED`订单，然后再发一遍MQ`库存-topic`的`NEW`进行重试，发送成功后更新本地消息表的订单状态为`SENT`。

### Redis/ZooKeeper/Etcd都是分布式KV数据库，它们之间有什么区别？

- Redis满足CAP中的AP，通过异步的数据同步保证最终一致性，主要用于高性能缓存的场景。为分布式锁提供了RedLock的实现，效率很低。
- ZooKeeper满足CAP中的CP，通过ZAB（ZooKeeper原子广播）协议保证强一致性，主要用于类似于文件系统的层级场景。为分布式锁提供了按顺序分配的实现，安全性很高，但是Watcher机制向客户端主动发送心跳信号，网络开销很大。
- Etcd满足CAP中的CP，通过Raft协议保证强一致性，主要用于同步微服务的配置。为分布式锁提供了CAS的租约机制，被动检查客户端是否仍然持有租约，网络开销很小，而且支持MVCC搜索历史快照。

### 你了解哪些RPC协议？知道gRPC/Thrift/JsonRPC协议吗？

- gRPC：HTTP2上的Protobuf。HTTP2携带流`id`、路径名`method`，Protobuf携带`params`/（`result`、`error`）。
- Thrift：Binary Protocol，每个字段表示成`字段类型 + 字段编号 + 字段值`。
- JsonRPC：Json字符串，包含协议版本、`id`、（`method`、`params`）/（`result`、`error`）。

## 解释分布式ID及其相关实现的优缺点（UUID、SnowFlake）

分布式ID需要满足：**全局唯一、单调递增、安全（不包含敏感信息）、高性能、高可用**。

| 分布式ID名称          | 有/无状态     | 方案                                                                                                                 | 优点                                                           | 缺点                                                                                                                                         |
| ---------------- | --------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 数据库自增主键          | 有状态，基于数据库 | 创建主键索引`PRIMARY KEY ("id")`，每次生成一个分布式ID时单调递增。                                                                       | 1. 实现简单                                                      | 1. 每次生成ID时，都会更新索引，CPU负载大<br>2. 存在数据库单点故障                                                                                                   |
| 数据库号段模式          | 有状态，基于数据库 | 记录每个号段的`id_max`/`step`/`type`/`version`，表示为业务`type`分配`[id_max, id_max + step]`区间内的号段，加载到内存里以供批量分配。`version`字段做CAS。 | 1. 更新索引次数更少，CPU负载更小                                          | 1. 存在数据库单点故障                                                                                                                               |
| Redis `INCR`原子自增 | 有状态，基于数据库 | Redis命令`INCR <key> 1`。                                                                                             | 1. 性能非常高                                                     | 1. Redis的持久化不能保证完全不丢数据                                                                                                                     |
| UUID（`v4`）       | 无状态，基于算法  | `uint128_t`值，纯随机数                                                                                                  | 1. 不会泄露任何商业敏感信息，因为不包含时间戳                                     | 1. 不能保证单调递增。<br>2. （UUID不适合作为数据库主键的原因）                                                                                                     |
| SnowFlake        | 无状态，基于算法  | `int64_t`值，时间戳、机房ID、主机ID、自增序列号，单机`1ms`可产生`4096`个唯一ID。                                                              | （**所有五个优点**）                                                 | 1. 如果单机`1ms`的请求书超过`4096`，则只能阻塞到下一毫秒，需要改造自增序列号的`bit`数。<br>2. 时钟回拨问题。系统时间不一定准确。<br>3. 强依赖机器ID，必须引入中心化组件，否则无法处理集群的收缩扩容的场景。<br>4. 时间戳会泄露商业敏感信息 |
| UUID（`v7`）       | 无状态       | `uint128_t`值，时间戳、自增序列号或随机数（`74bit`）                                                                                | 1. 删除了主机ID，因此不需要引入中心化组件，使用自增序列号就能唯一指定一次请求，`74bit`造成冲突的概率非常小。 | 1. 不能保证`1ms`内的有序性<br>2. 时间戳会泄露商业敏感信息                                                                                                       |

SnowFlake时钟回拨问题：NTP延迟、硬件时钟漂移都有可能导致操作系统时间戳不准确。现在的解决方案有：
- 拒绝服务。适合对可用性要求不高的环境。
- 等待追回。一直原地挂机，直到当前超过了上一次生成的分布式ID的时间戳为止，从而保证单调递增。适合NTP内网环境，要求时钟误差仅有几毫秒。
- 切换备用主机ID。向ZooKeeper/Etcd/Redis预先申请一个备用主机ID保存在本地，一旦发现时钟回拨问题，就立即切换主机ID，从而保证单调递增。适合生产环境，但是要防范注册中心脑裂。

现代的企业级解决方案（例如`TinyID`、`Leaf`），还会增加一些新特性：
- 双Buffer：使用号段模式时，快要耗尽时，提前异步请求数据库分配新号段。
- 解决时钟回拨问题：使用ZooKeeper/Etcd/Redis，切换备用主机ID。

## Nacos

`[TODO]`

# §12 设计模式

## §12.1 单例模式

### 实现单例模式的方法有哪些？

1. 枚举：初始化时线程安全；避免通过反射破坏枚举单例。

```java
enum Singleton {
    INSTANCE;
    public void hello() { System.out.println("Hello world!"); }
}

public class SingletonDemo {
    public static void main(String[] args) {
        Singleton instance = Singleton.INSTANCE;
        instance.hello();
    }
}
```

2. 静态内部类：初始化时线程安全；懒加载。

```java
class Singleton {
	private Singleton() {}
	private static class SingletonInner {
		private final static Singleton INSTANCE = new Singleton();
	}
	public static Singleton getInstance() {
		return SingletonInner.INSTANCE;
	}
	public void hello() { System.out.println("Hello world!"); }
}

public class SingletonDemo {  
    public static void main(String[] args) {  
        Singleton instance = Singleton.getInstance();  
        instance.hello();  
    }  
}
```

3. 双重校验锁：初始化时线程安全；懒加载。

```java
class Singleton {
	private volatile static Singleton INSTANCE;
	private Singleton() {}
	public static Singleton getInstance() {
		if(INSTANCE == null) {
			synchronized(Singleton.class) {
				if(INSTANCE == null) {
					INSTANCE = new Singleton();
				}
			}
		}
		return INSTANCE;
	}
}
```

# §13 Git

> Redis如何统计连续签到天数？
> 
> 两种方式：
> 1. 以日期划分：`YYYY-mm-DD -> BitMap(用户量)`，过期时间为一个月。用户量高，日期范围短❌。
> 2. 以用户划分：`用户ID -> BitMap(日期范围)`，永不过期。用户量低❌，日期范围长。

> Redis如何实现一亿用户的实时分数Top100排行榜？
> 
> 将用户按照分数阈值拆分成多个ZSet，每个ZSet只存储一定范围内的分数，Top100只需要取分数最高ZSet的前100个值就行。


# §A 场景题

> 给定200MB内存，求1GB文件中各个元素的出现次数。
> 
> 1. 使用Buffer分块读取。这是为了防止OOM。
> 2. 读取的每个元素模`p`得到哈希值`h`，存储到以`h`命名的文件中。这是为了防止`Map`的Key太多导致OOM。
> 3. 遍历每个文件，使用`Map`统计频次，直接`std::cout <<`，然后释放`Map`内存。

### 如何设计一个分布式系统？

分布式意味着通过网络调用远程方法，这带来了大量问题：
- 服务在哪里（服务发现）
- 服务有多少个（负载均衡）
- 网络出现分区、超时或者服务出错了怎么办（熔断、隔离、降级）
- 方法的参数与返回结果如何表示（序列化协议）
- 如何传输（传输协议）
- 服务权限如何管理（认证、授权）
- 如何保证通信安全（网络安全层）
- 如何令调用不同机器的服务能返回相同的结果（分布式数据一致性）

### 你们部门是怎么做流量回放的？用什么中间件？

流量回放是由测试他们执行的，我不太清除<u>我们</u>公司的流量回放中间件选型是什么。

但是我自己了解过`GoReplay`和`Keploy`：
- `GoReplay`通过`libpcap`库，拦截网卡驱动的内核态调用。使用起来是`gor --input-raw :80 --output-file ./output.gor`以端口为单位。社区已经很久不维护，不支持HTTPS。
- `Keploy`通过eBPF，拦截Socket`read()/write()`的系统调用。使用起来是`keploy record -c "命令行"`，以进程为单位。支持HTTPS，社区积极更新。

# §B 架构

> 如何设计秒杀系统？
> 
> 1. 将前端资源缓存到CDN上
> 2. 前端：活动开始前禁用按钮，下单时验证码，下单后锁定按钮，展示排队页面
> 3. Nginx集群：上层部署硬件级别的负载均衡器（F5、LVS）
> 4. 网关：Sentinel限流
> 5. 消息队列：削峰填谷

> 如何实现订单超时？
> TODO：？？？（https://www.bilibili.com/video/BV11f3jzTEss?p=6）（https://www.bilibili.com/video/BV11f3jzTEss?p=44）

> 如何防止重复下单？
> 
> Redis：`SET NX <用户Token>_<商品ID>_RECOMMIT EX 3~5秒`。

> 如何防止黑产刷单？
> 
> 手机验证码注册、图片验证码、账号异常风控限制、最低消费门槛。

> 如何保证分布式锁的安全性？
> 
> 基于Redisson的实现，保证强一致性：
> 1. 线程A以`SETNX UUID_线程ID EX 一段时间`作为Key添加Red Lock，保证只有自己才能释放锁，也防止Master宕机后不释放锁。
> 2. Red Lock等待超过半数的Redis实例从Master同步成功后，才判定从Redis集群获取了锁。
> 3. 设置Watch Dog，若线程A仍运行则每隔10秒刷新一次过期时间，保证锁不会被提前释放。

> 实现扫码登录。
> 
> 1. 电脑请求服务器，服务器生成二维码ID，返回给电脑，存储到Redis（`二维码ID -> 未使用`）。
> 2. 手机扫描二维码，服务器生成临时Token，返回给手机，绑定到Redis（`二维码ID -> 待登录, 临时Token -> 二维码ID`）。防止二维码被扫两次，电脑轮询或长连接更新二维码状态。
> 3. 手机点击同意，发送临时Token到服务器，服务器查询Redis得到`二维码ID`，生成电脑Token，绑定到Redis（`删除临时Token -> 二维码ID, 新增电脑Token -> 用户信息`）。电脑轮询或长连接更新二维码状态。

> 线上问题的排查思路。
> 
> 明确问题的现象与影响范围，评估严重程度，采取应急措施（服务降级、流量限制、回滚版本）。查看日志与监控表（网络/中间件）、代码分析、性能分析工具与监控工具，复现问题，考虑解决方案，复盘和总结。

### 在微博信息流推送系统中，推模式和拉模式的优缺点是什么？

- 推模式：博主将消息发送到所有粉丝的收件箱中。优点是粉丝读取速度非常快，缺点是粉丝数增多时发送耗时很大，占用数据库存储空间，很难实现关注列表分组功能。
- 拉模式：粉丝自行向博主们拉取并聚合消息。优点是彻底解决了发送耗时的问题，降低了数据库存储空间，扩展性很好。缺点是聚合耗时很大，加重数据库的负担，需要引入缓存。

# §C 项目八股

## DDD高并发抽奖模块

### 介绍一下你的项目

我用DDD的领域驱动设计思想，构建了一个高并发的抽奖模块。为了保证规则的可维护性，我将抽奖分为前中后三个环节，分别使用责任链和决策树来搭建流程。为了保证高并发，我会提前把抽奖活动的奖池列表、概率信息、流程节点加载到Redis，使用消息队列异步地更新数据库，使用Redis滑块锁进行二次复核，使用订单表状态做兜底。同时使用Redis实现了令牌桶限流算法，防止模块过载。

请问您对哪些方面感兴趣，我会详细介绍。

### 你为什么要做这个抽奖模块，聊一下它的背景

`[TODO]`：

### 什么是DDD？它与MVC的区别是什么？你是如何使用DDD的？

DDD（Domain-Driven Design）的全称是领域驱动设计，它是一种针对复杂业务逻辑的软件设计方法。

我理解的DDD在三方面与MVC有区别，分别是贫血模型/充血模型、`domain`/`infra`层的隔离、`domain`层的隔离。
- 贫血模型/充血模型：在传统的MVC中，我们的项目一般是` DAO --PO--> Service --VO--> Controller`，其中`Service`负责对`PO`进行处理得到`VO`。我们的业务逻辑会全都放在`Service`中，而不是放在PO中，我们称它为贫血模型，随着业务规模的扩大，`Service`会变得越来越臃肿。而在DDD中，我们将一部分业务逻辑下放到`Entity`，我们称它为充血模型。例如我们用户购买了积分，先通过`query用户by订单ID`得到了`用户`的实体，之后不必调用`Service`的`add积分By用户ID()`，而是直接调用`用户.add积分()`即可。
- `domain`/`infra`层的隔离：Domain层定义接口，Infra层实现接口。Infra层可以有很多的实现，但是都需要通过Adapter映射到统一的接口，这样更换实现时就不会影响Domain层，实现了解耦。
- `domain`层的隔离：我们将业务拆分成若干个Domain，每个Domain向外通过API提供DTO，隐藏了自己内部的业务细节，从而天然地防止领域之间混乱的引用关系，实现高内聚低耦合。

我的项目把DDD分成了五个模块：APP、Domain、Infra、API、Trigger。
- App层：应用启动，有`@SpringBootApplication`的启动入口。
- Domain层：定义接口。
- Infra层：实现接口。例如数据库、消息队列、外界API接口，通过Adapter封装成统一的接口。
- API层：定义Controller接口、DTO（也就是Request/Response）。
- Trigger层：实现Controller接口、创建定时任务（例如输出库存剩余量日志）、监听外界事件（例如消息队列）。

### 为什么要把抽奖分成前中后三个阶段？你是如何使用责任链与决策树的？/你项目的难点是什么，如何解决的？

我项目的一个难点是：面对着不同活动的复杂抽奖逻辑，如何构建一个可配置、可复用的抽奖策略决策模块。

`[TODO]`：决策树的节点与边的含义，使用的模版模式。详见简历的项目经历。

我将抽奖分为前中后三个阶段。
- 前阶段：检验用户是否有抽奖资格。例如是否被风控拉入黑名单、是否超出了每天/每月/每年的最大抽奖次数限制、账户是否有足够的积分参与抽奖。但凡不满足以上任意一个条件，用户都不能参与抽奖，这是一个线性的判定逻辑，所以我使用了责任链模式。
- 中阶段：根据用户的等级加载对应的奖池、生成随机数并映射到奖品、扣减奖品的Redis库存、生成Redis滑块锁、发送消息队列到MySQL做异步更新。
- 后阶段：根据奖品类型调用不同的奖品发放接口。

## Agent Chatbot

```java
OpenAiApi openAiApi = OpenAiApi.builder() // AI端点
	.baseUrl()
	.apiKey()
	.completionsPath()
	.embeddingsPath()
	.build();
	
ChatModel = OpenAiChatModel.builder() // AI模型
	.openAiApi(openAiApi)
	.defaultOptions(
		OpenAiChatOptions.builder()
			.model()
			.toolCallbacks( // AI MCP
				new SyncMcpToolCallbackProvider()
			)
			.build()
	);
	
ChatClient = ChatClient.builder(chatModel) // AI客户端
	.defaultSystem() // AI系统提示词
	.defaultToolCallbacks(
		new SyncMcpToolCallbackProvider()
	)
	.defaultAdvisors( // AI顾问
		PromptChatMemoryAdvisor.builder().build(), 
		new RagAnswerAdvisor(),
		SimpleLoggerAdvisor.builder().build()
	)
	.build();
```

| 表名                        | 作用       | 联系                                           | 字段                                         |
| ------------------------- | -------- | -------------------------------------------- | ------------------------------------------ |
| `ai_client_api`           | AI端点     | -                                            | API端点、API Key                              |
| `ai_client_model`         | AI模型     | 由一个`ai_client_api`定义                         | 模型名称、模型接入商                                 |
| `ai_client`               | AI客户端    | 由一个`ai_client_model`定义                       | 客户端名称                                      |
| `ai_client_advisor`       | AI顾问     | -                                            | 顾问名称、顾问类型、顺序、参数                            |
| `ai_client_system_prompt` | AI提示词    | -                                            | 提示词名称、提示词内容、描述                             |
| `ai_client_tool_mcp`      | MCP      | -                                            | MCP名称、传输类型、参数<br>(STDIO/SSE)               |
| `ai_agent`                | Agent    | -                                            | Agent名称、描述、渠道类型<br>(`agent`/`chat_stream`) |
| `ai_agent_flow_config`    | Agent工作流 | 由一个`ai_agent`定义<br>由一个`client`定义             | 智能体、客户端、顺序                                 |
| `ai_agent_task_schedule`  | 定时任务     | 由一个`ai_agent`定义                              | 智能体、任务名称、cron表达式、配置                        |
| `ai_client_config`        | 配置图边     | 由源头与目标定义<br>`ai_chat_model`/`ai_chat_client` | 源头/目标的类型与ID、配置                             |
| `ai_client_rag_order`     | RAG配置    |                                              |                                            |

# §D Agent

$$
\left\{
	\begin{aligned}
		\mathrm{Ａ\ \ Ｉ\ \ 一\ \ 天} & & \mathrm{人\ \ 间\ \ 一\ \ 年} \\
		\mathrm{不\ \ 言\ \ 而\ \ 喻} & & \mathrm{一\ \ 目\ \ 了\ \ 然} \\
	\end{aligned}
\right\}
$$
- 2026.01：OpenClaw
- 2026.02：Harness Engineering
- 2026.03：Hermes & CLI替换MCP & Claude Code源码泄露
- 2026.04：LLM Wiki
- 2026.05：SkillOpt
- 2026.06：Loop Engineering & Rubric
- 2026.07：Graph Engineering
- 2026.08：DeepSeek Harness & Grok Bot
- 2026.09：Jev & RSI(例如Harness^2)
- 2026.10：Pi 1.0(durable) & Muse & LayerFS 1.0
- 2026.11：dsh-superagent & Antigravity Orchestra
- 2026.12：Freehand(Harness精简化)

## RAG

### 什么是RAG？

RAG（Retrieval-Augmented Generation，检索增强生成）指的是在Agent的上下文中注入召回的最相近结果，从而补充LLM缺少的知识。LLM训练结束后的参数就固定下来了，它不知道最新的知识。后来SFT/LoRA的思路是使用最新的知识微调大模型的参数，但是训练成本会很大，还有可能破坏LLM原有的能力。RAG的思路是在上下文中补充知识，发挥LLM的Zero-Shot Learning能力。

### 什么是TF-IDF？

设文档库$D$中一共有$N$篇文档$\{d_1, d_2, \cdots, d_N\}$，给定查询$q=\{t_1, t_2, t_3, \cdots\}$，于是：

$$
\begin{align}
	\text{TF-IDF}(q, d, D) 
	& = \sum_{t\in q} \bigg(词频\text{TF}(t, d) \times 逆文档频率\text{IDF}(t, D) \bigg) \\
	& = \sum_{t\in q} \left(\displaystyle\frac{词t在d中出现的次数}{d的总词数} \times \log\left(\frac{N}{包含词t的文档数}\right)\right)
\end{align}
$$

其中TF表示局部相关性，IDF表示全局区分性，两者结合就能检索出相关的、有区分性的文档。

### 什么是BM25？

设文档库$D$中一共有$N$篇文档$\{d_1, d_2, \cdots, d_N\}$，给定查询$q=\{t_1, t_2, t_3, \cdots\}$，于是：

$$
\begin{align}
	\text{BM25} & = \sum_{t\in q} \bigg(
		平滑词频(t, d)\times 平滑逆文档频率(t, D)
	\bigg) \\
	& = \sum_{t\in q} \left(
		\frac{(1+k)\cdot\text{TF}(t,d)}{\text{TF}(t,d) + k\cdot\left(
			1-b + b\cdot\frac{|D|}{\mathrm{avg}(|D|)}
		\right)}
		\times
		\ln \left(1 + \frac{N - 包含词t的文档数 + 0.5}{包含词t的文档数 + 0.5}\right)
	\right)
\end{align}
$$

平滑指的是同一个词出现的次数过多时，相关性不应该无限地增大，还应该考虑文档长度的影响。其中$k$越大表示高频词更占优；$b$越大表示短文档更占优。

### 什么是IVF（IVF_FLAT）？

IVF（Inverted File，倒排文件）先对向量进行KMeans聚类构建IVF索引，然后给定一个查询向量$q$，第一步对聚类中心逐个计算相似度取Top-K，第二步通过倒排索引获取每个聚类的向量，第三步对这些向量逐个计算相似度取Top-K即可。

有两个重要的参数：
- `nlist`：KMeans聚类的数量。
- `nprobe`：第一次Top-K的值。

### 什么是HNSW？

HNSW（`/haɪəˈrɑːkɪkɔ/` Hierarchical Navigable Small World graphs，分层可导航小世界图）是一种类似于跳表的近似最近邻（ANN）算法。它构建了一个多层图，最下层包含所有数据点，逐级采样得到上层。搜索时从顶层的一个固定数据点开始，在每一层都贪心的移动到最近邻，然后跳转到下层，重复这一步骤。

有三个重要的参数：
- `M`：建立索引时每个节点最多连接多少条边。推荐值为`30`。
- `efConstruction`：更新索引时每个节点维护的最近邻节点的数量。
- `ef`：最终检索时的结果数量。越小越利于提高检索速度，越大越利于提高检索精度。
这三个参数都是越小越利于节省内存和提高建图/检索速度，越大越利于提高检索精度。

### RAG的作用是什么，涉及哪些流程？

LLM训练完毕后的参数是固定的，预训练的知识只有通过微调才能更新，而且微调的可解释性也很差。RAG（Retrieval-Augmented Generation，检索增强生成）允许LLM在生成答案之前先检索外部数据库的内容。

离线构建：数据清洗（各种格式→文本）、切Chunk、过Embedding。
在线召回：Query改写，倒排+向量召回、RRF/Reranker重排

### RAG为什么要切Chunk？如何切Chunk？如何避免切Chunk导致语义缺失的问题？

为什么要切Chunk：
1. LLM的上下文窗口长度有限。
2. 希望精准召回最相关的段落，防止其它无关的信息误导LLM。

切Chunk的整体原则是：Chunk长度`256<=x<=1024`落在Embedding的甜点区间内，设置`>=10%`的重叠防止关键信息被截断，每个Chunk要附带Metadata用于过滤。
- Chunk长度
	- 太小会破坏语义信息，太大会降低检索精度。
	- 2024年的Embedding模型上下文长度只有`512`，到2026年（例如`Qwen-3.5-Embedding`）提升到了`32K`。所以只要厂商能保证召回精度不下降，那么我觉得Chunk的长度上限可以进一步提高。
- Chunk切块
	- **固定窗口切块**：实现最简单，但是很可能会断章取义。例如“该保险条款适用于医保报销场景，但以下不可抗力因素除外”，此时固定窗口切块就会造成严重的误导。
	- **滑动窗口切块**：相邻两个Chunk之间存在交集。优点是适用于聊天记录、播客采访的这种明显关联上下文的场景，缺点是会增加存储量。
	- **结构切块**：利用结构化文档中的标记作为分隔符。例如Markdown有`#`章节标记，HTML有`</>`语义标签，代码有`def/function/class`定义类和函数的关键字。优点是能自然的保留语义信息，缺点是必须要求是结构化文档，而且单个章节的长度不可控。如果发现单个章节的长度太长，就递归地切块。章节太长就按照`\n`拆成段落，段落太长就按照`。`切成句子。
	- **语义切块**：使用LLM搭建一个Pipeline用于分块。有的Pipeline是计算相邻句子之间的语义相似度，如果相似度突然下降就切成一个Chunk；还有Pipeline是让LLM每次插入若干个分块标记，迭代次数越多Chunk就切的越小；还有的不用Pipeline，直接训练一个LLM做端到端处理。优点是最能保留完整的语义信息，缺点是计算开销会更大。
	- **模态感知切块**：主动检测多模态信息的类别，对症下药。例如对于表格——表格太长就按行切Chunk，每个Chunk都要携带表头信息；表格太宽就按列切Chunk，每个Chunk都要携带主键信息。再例如对于图片，通常会扔到VLM里作Caption，然后把Caption和图像本身一起拼成一个Chunk。
	- 现在社区已经有很多成熟的解决方案了，比如LangChain预置了很多`Splitter`类，Spring AI也集成了Apache Tika框架。这些解决方案往往会把以上策略结合起来，达成更好的效果。
- Metadata
	- 来源信息：这个Chunk属于哪个源文档，文件名称是什么，信息来源是什么，收集时间是什么。
	- 位置信息：这个Chunk在源文档的哪个位置，章节编号是什么、所在页数是什么。
	- 模态信息：这个Chunk是哪个类型的，标题文本/正文文本/表格/图片。

防止语义缺失：
1. 使用**滑动窗口切块**或**语义切块**。
2. 召回Chunk时加载其它相邻的Chunk。
3. Anthropic提出`[Embed(LLM(局部,全文)), Embed(局部)]`的Embedding设计方案，保留Chunk在文档中的位置信息。

### RAG如何避免幻觉？

- 提高RAG召回质量，覆盖Query所需的内容。
- Rerank后得到相关性分数，使用阈值卡最低值。这个阈值没有通用值，需要根据业务确定，一般在`0.3~0.6`之间。
- 在System Prompt明确要求只能参考Chunk内容，输出内容要标注Chunk来源，若无Chunk则回答“无法回答该问题，申请人工客服”。
- 引入LLM Hook做最后的防幻觉校验。

### 如果RAG召回的Chunk自相矛盾，该怎么办？

- 在离线入库时，事先对Chunk本身做RAG，交给LLM做冲突检测。如果检测到冲突则等待人工审核。
- 在业务层面，按照Chunk的来源指定可信度，让LLM优先使用可信度更高的Chunk。
- 如果可信度一致，则应该自动FailBack到人工客服，同时异步地记录存在冲突的原因，等待人工审核。

### 如何评估RAG的效果？

- **Hit@K**：TopK中是否至少命中了一个Chunk。适合评估QA任务。
- **Recall@K**/**Precision@K**：$\displaystyle\frac{A\cap \mathrm{TopK}}{A}$/$\displaystyle\frac{A\cap\mathrm{TopK}}{\mathrm{TopK}}$。
- **MRR@K**：$\displaystyle\frac{1}{第一个命中的\mathrm{Chunk}的排序}$。适用于一个Chunk就能覆盖Query的场景，缺点是不会考虑后面命中的Chunk
- **DCG@K**/**NDCG@K**：$\displaystyle\sum_{\forall b_i\in\mathrm{TopK}}\frac{2^{r_i} - 1}{\log_2(i + 1)}$/$\displaystyle\frac{\mathrm{DCG@K}}{理论\mathrm{DCG@K}最大值，即\mathrm{IDCG@K}}$。考虑到不同Chunk的重要程度$r_i$不一致。
- **客户追问率**/**客户评价情况**/**转人工率**。

## 工作经历 - 审核Prompt Pipeline

### 大模型提取违规判定依据，可能会产生幻觉，如何解决？

我会考虑引入一个参数量更大的模型用于验证。当前一个大模型提取完判定依据后，我会把网站内容和判定依据发送给大模型，让它判断：“给定这个网站内容，你来判断它的判定依据是否准确”，如果不准确的话，就让人工介入来做最终的判断。

### KNN算法的K值是怎么选的？

我有两种思路：

<u>在机器学习的角度</u>：使用机器学习的一些自适应KNN算法，来自动估计K的最佳参数
- 比如DANN，它提出了一个假设，就是某个聚类的边界不一定是标准的球形，它有可能在某些方向上进行拉伸，那么传统的欧几里得距离就不太适用了，我们需要重新选一个新的距离计算方式。比如如果这个聚类在某个方向上进行拉伸，那么我们在计算距离的时候，也要把这个拉伸的效果抵消掉。然后用这个新的距离计算方式做后续的KNN迭代运算。
- 比如VKNN，它认为数据点分布密集的地方，更有可能有更多的类，所以加大这里的K值，反之遇到数据点分布稀疏的地方，就不用分配那么多的K值。

但是这些都是将近10年前的工作了，我试过之后发现效果都不太理想。因为现在的大模型特征维度太高了，之前工作的很多假设都不成立。比如说，现在的聚类几乎不太可能是球形了，反而更像是瑞士卷这种不规则形状，我知道后续有些机器学习研究方向专门研究这种流形，但是感觉模型过于复杂了。再比如数据点密集的地方，其实不一定对应着更多的类，也有可能是数据抽样的时候本身就不均匀，例如网络上合法网站的数量一定远大于非法网站的数量，它有一个长尾分布的趋势，我们需要为那些极端的违法情况做细分，而不是对常见的合法情况做细分。**所以我排除了这种思路**。

回想一下，我们选择K值的最终目的是让机器审核的结果更准确，那么我们直接从审核的业务指标入手。

<u>在业务指标的角度</u>：手动设计实验，按照指标结果来估计最佳值。我可以给`K`设置一个梯度，例如`K=1`,`K=5`,`K=10`,`K=20`,`K=40`，分别执行上面的算法，得到对应的Prompt。然后我从数据库里抽样1000条真实的网站内容样本作为测试集，看看这些Prompt在这个测试集上的召回率和准确率，计算`F1`分数，判断哪个Prompt的效果最好。这样我们就从业务角度得到了最佳的阈值。**最终确定`K=30`的时候能达到最佳效果**。

$$
\mathrm{F1} = 2 \times \frac{准确率\times 召回率}{准确率 + 召回率}
$$

### 什么是Rerank？

RAG在召回阶段返回的结果可能不太精准。这时Rerank模型可以对这些结果进行二次排序，确保把最相关的结果放在前面。但是推理一次的计算成本会很高，而且Context的长度也只有几千Token，所以它只适合精细排序的场景。具体来说，它会接受一个Query和几百个Document，然后计算得到Logits，作为这个查询和这些文档的相关性分数。

### Rerank和Embedding的区别是什么？

Embedding侧重于检索两端文本的语义是否相似，Rerank侧重于判断两者的问答关系是否强烈。比如说给定两句话：`我爱吃苹果`、`我爱吃红苹果`，Embedding和Rerank都会认为这两句话语义很相似。但是给定另外两句话：`你爱吃什么`、`我爱吃苹果`，Embedding就会认为两者的语言相似程度下降了很多，但是Rerank仍然能判断这种问答场景的相关关系。

### 如何选择Reranker模型？

比较知名的Reranker有BGE-Reranker和Qwen3-Reranker两个系列，我的体验是在0.8B这个量级下，BGE-Reranker还是有点按照出现的高频词做匹配，而Qwen3-Reranker效果要更好一些。例如给定一条审核规则：`网站不得出现赌博信息`，现在有个网站的内容是：`警方严厉打击网络赌博犯罪`，BGE-Ranker一看，有`网络赌博`，判定的相似分数会偏高。现在有另外一个网站的内容是：`在线菠菜，首次充值返点50%`，BGE一看，它识别不出`菠菜`是`博彩`谐音，不知道`返点`描述的是线上赌场的代理。所以在中文审核场景下，它的能力是不太理想的。而Qwen3-Reranker就可以更深层次地理解语义信息，这类误判的情况会少很多。

我使用的模型是Qwen3-Reranker-0.8B，占用显存很少(≈1GB)。而且`30`多条审核依据加起来也才2K Token，对于几千Token的Context长度来说也是绰绰有余的。

### 如何选择Reranker的阈值？

我会提取出Rerank结果中最大相似度的值是多少。如果`>0.85`，那么就直接合并；如果`<0.60`，那么就直接判定为新的类别；如果刚好卡在`[0.60, 0.85]`这个区间内，就由人工手动评判。

那么这里有个问题，人工评判的工作量会不会很大呢？其实是不会的。由于我们一开始就拿10000条Bad Case来做聚类，其实已经覆盖了大多数情况，现在的人工评判环节只是查漏补缺。而随着人工评判次数的增加，越来越多的Corner Case都会被覆盖到，留给人工评判的机会就会越来越少。

## Agent

### 什么是Agent？与LLM有什么不同之处？与Workflow有什么不同之处？

Agent的思想是，我们让LLM本身作为一个推理引擎，让它自己决定执行流程，包括调用什么工具、什么时候停止运行。从而让Agent有能力与真实世界交互。

LLM的缺点：
- 自主性差：只能被动的响应用户的输入。
- 互动性差：无法通过Function Call调用工具，与真实世界无法进行互动。
- 连续性差：对话之间是无状态的，无法实现长期记忆。

Agent如何解决：
- 循环机制：例如ReAct架构（`Planner`/`Executor`/`Verifier`），最终由`Verifier`自主决定是否开启下一轮调用。
- Function Call：通过MCP Tools与外界互动。
- Memory：把Memory和之前的Messages合并在一起，作为Prompt输入给LLM。

传统的LLM有四个问题：知识被冻结、无法行动、无状态、无法自主纠错。
- **知识被冻结**：LLM的参数固定在训练完成的那一刻。Agent通过MCP Tools，可以从环境中获得最新的知识。
- **无法行动**：LLM只能输出字符串。Agent通过MCP Tools，有了操作外界环境的能力。
- **无状态**：LLM只能手动传输上下文才有记忆。Agent通过Memory机制保证上下文连贯，其中短期记忆保存单个Session内的信息，比如对话记录和执行步骤，长期记忆保存跨Session的信息，比如用户偏好和环境信息。
- **无法自主纠错**：LLM输出之后无法得知自己的答案是否正确。Agent可以检测到某一步执行失败、分析原因、换一种方法重试。

Workflow本是上是一个确定性的流程图，LLM只是用于执行其中某个节点的任务，不参与到决策中。
- 优点：行为完全可预测，容易测试和排查，适合流程非常固定的业务。
- 缺点：灵活性差，需要事先列举出所有的条件分支，这时才推荐使用Agent。

### Agent兴起的前提条件是什么？为什么2025年才火起来？

- LLM的逻辑推理能力、指令遵循能力都得到了极大的提高，现在有能力去规划复杂的任务。
- 工具调用有了最佳实践。OpenAI在2023年提出了Function Calling，Anthropic在2024年提出了MCP，这些都降低了工具的开发和迁移成本。
- Agent框架生态越来越完善。LangChain、LangGraph、DeepAgents这些框架简化了Agent开发的流程。

### Agent由哪些部分和组件构成？

- 基础层面：LLM基础模型、记忆(长短期)、工具、文本指令(Prompt/Skills)
- 产品层面：消息网关Gateway(跨机器调用/钉钉企微邮箱接入)、Hook、Plugins及其应用商店
- 工程层面：沙盒、Session持久化、Trace可观测性、长短期记忆的存储选型、运维监控Dashboard
- 业务层面：测评(Rubric)、Agent Teams、自进化Evolve

### 你如何编写Prompt/Skills？

Prompt格式：
- 角色设定：你是一个专业的`程序员`/`文案策划`/`翻译`。
- 任务描述：介绍任务的背景信息，把任务描述的更清晰、更具体、尽量不要出现歧义。
- 输出格式：指定输出格式是纯文本/JSON/Markdown，以及输出什么字段，每个字段的含义/风格/语气/长度。
- 少样本：给定一些输入输出用于提示大模型。

进阶技巧：
- 手动模拟CoT，`Think step by step`。
- 根据模型输出不断调整Prompt，但是要注意不要过长，否则模型的指令跟随能力会下降。

### Prompt/Context/Agentic/Harness/Loop/Graph Engineering的区别是什么？

- Prompt工程在单次交互内引入了文本指令模版，用于少样本学习，缺点是每次交互之间互相独立，无法维护任务状态。
- Context工程在长期交互内引入了RAG、MCP、Memory、上下文压缩，用于让模型与外部交互、控制上下文长度。
- Agentic工程引入了工具，有了与外界交互的能力。同时探究多个Agent的协作（主子Agent编排/OpenClaw数字员工去中心化交流），将它们编排成循环、树状、层级的结构，例如现在主流的ReAct模式与SDD。
- Harness工程引入了流程约束（`Types -> Config -> Repo -> Service -> Runtime -> UI`）和可观测性MCP（`Chrome Devtools`），所有文档都以Markdown形式渐进式披露给Context，人工只需要构建环境。
- Loop工程开始关注长程任务的稳定性，例如`/goal`模式。
- Graph工程会让Loop之间互相交流、互相监督。传统的Loop Engineering的起点是一个单一的Goal，整个Loop都是为了这个Goal而运作的。但是这个Goal不一定准确，不一定能完全衡量用户的真实初衷，有可能为了优化一个单一指标而不惜一切代价，甚至牺牲其他指标，这类似于Reward Hacking/过拟合的问题。

### Graph Engineering和Workflow都是图结构，它们的区别是什么？

Workflow类似于工厂流水线，每一步都是提前确定好要做什么的，这样做容易导致误差的传播和累积。Graph Engineering可以理解为多个Loop Engineering的结合体，每个Loop都是动态确定的。

### 如何保证Vibe Coding的代码质量？

1. 制定架构规范，编写`Agents.md`（技术栈、项目结构、模块作用），编写`Rules`（代码风格、API格式），约束Agent的行为。
2. 使用Spec或Plan模式，生成执行计划后由人工介入做细化，然后让Agent生成代码并执行测试，循环这一过程直到验收通过。
3. 交给子Agent做校验，最后人工Code Review。
4. 把重复的流程沉淀成可复用的Skill。例如开发一个Feature之后，我需要把它涉及的上下游、设计思路写到部门的知识库里面做存档。在开发了很多Feature之后，我意识到我可以写一个Skill来自动化地根据代码变更来生成知识库存档。

### 像Cursor这样的IDE，是如何统计AI生成代码占比的？

Cursor首先会记录通过TAB补全或Agent生成的每一**行**代码签名，然后读取Git提交记录来逐行匹配签名，从而统计AI生成的代码量。这里的单位是**行**，因此使用Formatter会干扰Cursor的统计功能。

### 什么是MCP？它与Function Calling有什么区别？

```mermaid
sequenceDiagram
    actor user as 用户
    participant tool as 网络搜索
    participant gateway as OpenAI网关
    participant model as 模型

    user ->> gateway: 今天适合出门吗?
        rect rgb(230, 245, 255)
            Note over gateway, model: Function Calling
            gateway ->> model: 今天适合出门吗?<br/>可用工具: 网络搜索
            model ->> gateway: 调用网络搜索
        end
        rect rgb(255, 235, 235)
            Note over tool, gateway: MCP
            gateway ->> tool: 调用网络搜索
            tool ->> gateway: 网络搜索返回: 今天是晴天
        end
        rect rgb(230, 245, 255)
            Note over gateway, model: Function Calling 阶段
            gateway ->> model: 网络搜索返回: 今天是晴天
            model ->> gateway: 今天可以出门
        end
    gateway ->> user: 今天可以出门
```

MCP是Anthropic提出的标准，服务提供商实现MCP Server，Agent通过MCP Client使用外部服务。MCP底层走的是JSON-RPC协议，可以通过STDIO或SSE进行通信。

MCP与Function Calling的区别：当用户向网关发送请求时，网关先会把工具列表传给LLM，LLM按照特定的格式返回调用工具的参数，这一过程称为Function Calling；网关会把调用工具的参数发送到工具，工具按照特定的格式返回调用结果，这一过程称为MCP。两者是互相配合的关系，不存在一者替代另一者的说法。

### 如何设计一个好的MCP工具？

1. **保证功能的原子性，工具的功能之间不要有重叠**。
2. **给工具的名称`name`加上命名空间，详细描述`Description`避免有歧义，传参的时候尽量使用扁平的数据结构（嵌套的JSON容易导致幻觉）。**
3. **错误提示要更明确**。工具出错时，要显示错误原因、改进措施。比如`查询某一天的订单`，日期格式错误的时候，不能只返回一个`HTTP 400 Bad Request`，需要返回明确的错误原因是`输入日期格式错误，格式应该为YYYY-mm-DD`。
4. **延迟加载（`defer_loading`）**：只加载工具的`Name`和`Description`，调用工具时再加载形参的含义和用法。

### 什么是PTC？它与MCP的区别是什么？

程序化工具调用（Programmatic Tool Calling）指的是Agent调用MCP工具时，先编写一段Python代码，发送给远程的沙箱做执行，然后把工具的返回结果进行清洗和汇总，最后返回给Agent。
- 节省Token：在脚本内执行数据清理后才返回给Agent，避免全部注入到Context。
- 降低延迟：传统的多次MCP会经过多次RTT，但是PTC只需要一个RTT。

### 什么是CLI？它与MCP的区别是什么？

CLI指的是我们只需给Agent提供一个`bash`MCP，通过CLI调用工具。在2026年3月，CLI这个概念进入到了国内，紧接着飞书/钉钉/企业微信都发布了自己的CLI。

CLI的优点是省Token和效率高：
- 省Token：LLM预训练就已经引入了CLI的使用方式，不必像MCP那样每次都从上下文学习Metadata
- 效率高：可以通过Shell语法（&&符，管道符），来方便的编排、批量调用CLI，避免多次MCP调用的延迟，适合个人场景。
- **可以固定API的版本，适合做分发与AB实验**

MCP的优点是可控和安全：
- 可控：MCP底层走的是Json-RPC，而Json自带特殊字符转义和Schema校验，因此大模型可以参考MCP工具的Metadata，进行更精准的调用。还可以以工具为单位进行细粒度的权限管理和调用审计。
- 安全：MCP工具有原子性，它的功能是有限的，造成的影响也是有限的，所以大模型幻觉的造成的后果也是可控的，尤其是在企业云端，很多用户共用一个Linux实例的场景。CLI虽然也有Sandbox，但是也有很多漏洞能绕过限制，有安全风险

### 什么是Skills？它与Prompt的区别是什么？

传统的Prompt工程由于要覆盖所有边界情况，所以往往会产生上下文腐败的问题。而Skill会把Prompt封装成一个文件夹，可以按需加载。在处理简单任务时控制上下文长度，在处理复杂任务时瞬时加载大量的Prompt。

Skill分为三层：元数据层、指令层、资源层。
- 元数据层（Metadata）：`SKILL.md`的元数据，包括名称、描述、版本号。这一部分占用的Token很少（`<1%`）。LLM会先加载所有Skill的元数据。
- 指令层（Instruction）：`SKILL.md`的正文部分。这一部分占用的Token也很少（`<10%`）。LLM会按需加载指令，这种技术也叫做渐进式披露。
- 资源层（Resource）：提供领域知识和外部数据源。这一部分占用的Token很多。LLM对于Resource的内容用的是“用完即弃”的策略。

### 什么是Plugins？

Plugins是一种扩展机制。一方面，它可以把MCP、Skills、Agent打包起来，另一方面，它可以Hook Agent的行为，例如拦截消息、监听事件、更改执行流程。

例如我常用的一个Plugin叫作[`opencode-notify`](https://github.com/kdcokenny/opencode-notify)：有的时候Agent想调用一些高风险的工具，需要我来手动确认，但是我总不能时时刻刻都盯着对话框，所以经常会出现Agent等了很长时间我才意识到需要点个按钮，这个插件可以通过Hook检测到这种情况，直接调用一次系统通知，提示我点这个按钮。

### 如何实现MCP Tools列表的动态更新？

每次请求时携带的上下文`message[]`有四部分：System Prompt、历史消息、当前用户输入、可用工具列表。每次更新MCP Tools列表时，只需更改可用工具列表即可，可以理解为栈顶元素用完就扔。

### 远程Skills仓库发生了更新，如何同步到本地Agent？

首次启动Agent时到远程仓库做全量同步，缓存到本地，然后定时检查更新。

### Agent是如何处理大量的工具发现的？什么是TST？

Tool Search Tool（TST）。一开始Agent只能看到一个工具，就是TST，这个工具用于搜索出$n$个其它的工具。经过这一轮之后，Agent有了$n+1$个工具，继续后面的任务的操作。如果召回的工具不准确，可以考虑加大$n$的值。为了防止多次调用TST污染上下文，可以使用上下文卸载。

Spring AI发布过一篇关于TST的实验报告，我记得它给Agent提供了28个工具，最终结论是虽然TST会让Agent Loop轮数变多，但是总的来说能至少节省30%的Token。

### Agent是如何处理大量Skills的？

第一步是做检索——应用市场往往有数以万计的Skill，其中XX平台的总量级达到了
1. 根据Skill Metadata的标签做粗检索，通过对场景和功能做筛选，防止后面召回一批语义相近但适用范围完全不同的Skill。比如阿里国际和淘天都有自己的全站推平台，都向商家提供了分析广告投放效果的Skill，它们的语义非常相近，但是涉及的平台完全不一样，经验也不相同。
2. 走RAG的路，查询改写+倒排召回+向量召回+RRF/Rerank。

第二步是压缩上下文——Skills加载后会一直占用上下文，导致上下文被稀释。
- 上下文卸载：走MCP Tool的路，我们把加载Skills视为`read`工具的一部分，这个`read`工具会返回大量的文本，那么过一段时间后卸载掉即可，同时留下一个ID用于检索工具返回的内容。
- 上下文压缩：走短期记忆的路，我们把之前的所有`messages`压缩成一个`TaskStatus`结构体，记录任务执行的状态。
- Skill Fork：走子Agent的路，我们在Skill的Markdown文件的`frontmatter`中声明Skill类型（`context: fork`）和参数Schema（`arguments: ...`）。当Agent尝试加载这个Skill的时候，会传入参数值用于填充Skill中的字符串模板，最后开启一个子Agent。子Agent的上下文包含自己的System Prompt（例如`plan`/`agent`权限之分）、填充字符串模板后的Skill、运行环境Context，目前只有Claude Code和VSCode Copilot支持这个特性。

### 什么是ReAct框架？

ReAct是目前Agent最主流的执行模式，也就是循环做推理和执行（`Planner -> Executor -> Verifier`），直到`Verifier`判定任务结束或超出最大循环次数为止。

ReAct的意思是`Reasoning + Action`，可以与外部环境和MCP工具交互，幻觉风险更低。而CoT只有`Reasoning`，没有执行这一步，只能依赖模型内部知识，幻觉风险更高。

### 介绍一下Agent Loop的流程

Agent Loop包含大小两个循环：
- 大循环是用户输入指令，交给Agent执行，最后返回结果，开启下一次循环。
- 小循环是Agent调用工具，把工具的返回结果添加到消息末尾，开启下一次循环。

### 为什么需要上下文压缩？

- 上下文窗口：LLM的Context窗口长度有限。
- 上下文腐败：Context过长容易导致上下文腐败，降低LLM的指定遵循能力。
- 成本过高：Context越长，进行一次对话的成本就越高。

### 什么是SDD？

规范驱动开发（Spec-Driven Development）：在编写代码之前，必须编写一份详细精确的规范。

- Spec Kit：注重严格流程。步骤有：确立原则`constitution`、创建需求`specify`、创建方案`plan`、创建任务`tasks`、执行更改`implement`。
- `kiro`：注重快速迭代。步骤有：需求分析`requirements`、创建方案`design`、创建任务与执行`tasks`。
- OpenSpec：注重变更隔离。步骤有：头脑风暴`explore`、创建工件`proposal`、执行更改`apply-change`、存档更改`archive-change`、

### 什么是OpenSpec？

OpenSpec是一种用于管理Agent开发规范的命令行工具。它能生成市面上常见的Agent适配格式，例如Claude Code、Codex、OpenCode、Trae等等。

OpenSpec规定了很多工件（Artifacts），定义了需求的场景、是什么、为什么、怎么做：
- `specs/.../spec.md`：包含若干需求(Requirement)，每个需求包含若干场景(Scenario)
- `proposal.md`：是什么、为什么。
- `design.md`：怎么做。
- `tasks.md`：做的步骤。

```shell
workspace:
├─.opencode
│  ├─command
│  │      opsx-apply.md
│  │      opsx-archive.md
│  │      opsx-explore.md
│  │      opsx-propose.md
│  └─skills
│      ├─openspec-explore # 阅读代码、按需生成工件用于记录发散性想法
│      │      SKILL.md
│      ├─openspec-propose # 创建变更、强制生成工件用于细化开发规范
│      │      SKILL.md
│      ├─openspec-apply-change # 执行变更，编辑tasks.md来更新进度
│      │      SKILL.md
│      └─openspec-archive-change # 存档变更
│             SKILL.md
└─openspec
    │  config.yaml
    ├─changes # 存储所有变更的目录
    │  └─archive
    └─specs
```

### 介绍一下OpenClaw

OpenClaw是一个Agent的运行时环境，支持记忆检索、会话管理、并发控制等功能。Gateway会监听外部的Channel事件（例如飞书、Telegram），把消息发送到队列中。
- 队列有`collect`和`steer`两种模式，前者将所有排队的消息合并到一起，后者将消息立即插入到当前会话中。
- Memory有关键字和RAG两种模式，前者在`memory.md`中做精确检索，后者到向量数据库检索相似片段。
- Context支持上下文压缩和自动归档，一个`SessionKey`可以对应多个Session的`SessionId`。
- 支持MCP和Skills，官方推荐从ClawHub搜索Skill。

与传统AI不同之处：
- 原来是单个Session的交互，现在可以指定一个复杂的任务，自动地拆解任务、执行任务、重试任务。
- 支持设置定时任务自动触发，有了On Call的感觉。
`[TODO]: 具体的原理`

### 介绍一下Hermes

Hermes会创建后台任务自动回顾历史对话记录——判断其是否有价值，然后创建Skills；同时会检测失败点，然后更i性能Skills。这个过程成为KEPA（Knowledge-Enhanced Prompt Adaption）反向传播。

优点：
- 渐进式积累：随时使用时间的增长，Agent会越来越聪明。
- 可解释性强：Skills是自然语言，能够方便的读懂，方便的迁移到其它Agent。

缺点：
- 后台任务使用的LLM决定了Agent的能力上线。它可能分不清`重要的经验`和`不重要的噪声`，所以Skills的质量参差不齐。

### OpenClaw带来的安全风险有哪些，你如何解决？

**总结：扩大了攻击面**。
- **向公网暴露端口`18789`**，容易被`nmap`扫描到，利用CVE攻击。配置主机名为`localhost`，对端口`18789`建立防火墙，设置随机端口号（阿里无影），让网安做巡检告警通知。
- **篡改/删除系统文件**。要做好权限管理，甚至分配一个独立的Runtime沙箱做隔离。
- **读取敏感数据并向外泄漏**，例如API Key、公钥私钥。采取“权限最小化”原则。
- **ClawHub商店包含恶意Skills**，做注入攻击。本质上属于供应链攻击，可以企业自建ClawHub，层层筛选保证Skill的安全性。让LLM做静态分析，让Runtime沙盒做动态分析。
- **成本不可控**，Token消耗量无法事先估计。设定循环执行的最大次数。

### 介绍一下NanoClaw源码

`[TODO]`

### 介绍一下Claude Code源码

1. 基建层：Prompt、Claude网关（支持轮询/WebSocket/SSE）。
2. 服务层：MCP Server&Client、LSP、OAuth认证、OpenTelemetry遥测。
3. 查询层：类似于`@Service`，支持上下文压缩、Token估算等工具。
4. 工具层：文件操作（增删改查）、Shell（`Bash/PowerShell`）、联网搜索、定时任务、加载MCP和SKills。
5. 命令层：解析斜杠命令。
6. UI层：React组件做渲染、缓冲、布局。

`[TODO]: Agent身份，参考语雀文档`

**上下文压缩**：
1. **微压缩**：每次对话前都会执行一次微压缩。执行预先制定的规则来清理陈旧的、大块的工具输出结果，例如`read`、`write`、`bash`、`websearch`等等，只清理白名单的工具输出结果。
2. **自动压缩**：当Context上下文长度触发阈值的时候执行一次自动压缩（大约`90%~95%`），发送到LLM得到压缩结果。
3. **会话记忆压缩**：直接使用已经积累的会话记忆作为摘要。这种压缩是渐进式的，不会像传统压缩那样一次性替换所有消息。
三层压缩机制渐进式降级，每一级压缩损失的信息越来越高。而且它在压缩时保证不会切断一段连续的`tool_use`和`tool_result`。最大程度地保证了信息的传递。

### 你们部门是如何使用AI来提效的？你觉得AI最终会发展成什么样子，你的展望是什么？

我们部门：
- 辅助开发，提高员工的开发效率。

其它公司：
- **把边缘业务的SOP整理成Skills，员工可以快速上手**。
- 对于繁琐的订单排查工作，我们需要在多个系统、多个页面、多个数据库表之间来回切换。**用Skills把琐碎的原子步骤串联起来**，提升端到端工作的效率。

未来展望：
- **从工具变成数字同事**。“一人公司”——一个Leader带着很多个Agent组成一个团队。
- **多Agent协同**。单个Agent可能会出现幻觉，甚至失控。多个Agent划分成专门用于规划的、执行的、监督的。

### 长程任务 & Harness & Loop的难点是什么？

- 误差积累：一步错步步错
- 原地复读：卡在一个步骤一直原地重试
- 上下文污染：无关信息作为噪声，稀释注意力权重
- 验收标准：不能自己又当选手又当裁判

### 你在算法岗层面有没有什么成就/学习经历？

`[TODO]: OpenClaw + Claude Code源码 + 自己写的DeepAgents项目`

## Agent Teams

### 相比于单Agent，Agent Teams/MultiAgent的优点是什么？

Agent Teams是指多个Agent协同完成一个任务，并且每个Agent都有自己的分工，可以通过中心化的主Agent负责整合结果，也可以通过去中心化的消息队列或共享状态做HandOff。

不使用单Agent，而是使用Agent Teams的原因和优点：
- 不再受制于单个Agent上下文窗口的长度限制，Agent之间可以方便的做HandOff。
- 每个Agent都能发挥自己最擅长的技能，实现专业分工。
- 多Agent可以并行执行。
因此能处理更复杂的长程任务。

Agent Teams曾经有段时间是一比一模拟人类的组织体系，比如小组部门、三省六部。但是Agent其实不擅长归纳总结，要么会丢失一些关键信息，要么会造出可读性不强的AI文言文；其次Agent Teams必须要有很厚重的Harness工程约束，例如不能让Agent之间直接通信，只能做任务派发/汇报，这引入了很大的复杂性，很容易出现崩溃。

Agent Teams之间的任务交接Prompt：
- 本次任务的目标
- 每次调用工具的日志（工具名称、调用次数、主要用途）
- 执行阶段清单（阶段名称、目标、使用的工具、做了什么动作）
- 与任务直接相关的发现、对整体项目有参考价值的发现
- 参考资料（代码的文件路径、类名、方法名、行号）+（网络搜索的关键词 + 信息来源）+（思考过程）
- 做出的假设（默认的开发环境依赖、用户模糊的意图）

### 中心化/去中心化（Supervisor/Swarm）Agent Teams的优点和缺点是什么？

- **Agent Supervisor（中心化Agent Teams）**：主Agent负责编排流程，开若干个子Agent并行执行任务。优点是各个子Agent之间职责清晰，出了问题可以快速定位，可以让主Agent动态重试或调整环节。
- **Agent Swarm（去中心化Agent Teams）**：Agent之间通过共享的消息队列或状态空间自行沟通和协商。缺点是没有用于协调和分配任务的角色、无法保证执行顺序的稳定性，工程上不可控。

所以实践中一般选择中心化的Agent Teams。为了降低成本，主Agent可以使用更好的模型。但是推荐选择同一系列的模型，防止Agent跨协议和跨风格，否则一个LLM使用的代码风格，另一个LLM很可能看不懂。

### 在Coding Agent中，如何设计HandOff？

- Metadata：本次Session的ID、Git仓库的名称/Owner、Issue编号与内容、更新时间、BUG现象/触发方式/预期行为
- Analysis：判断Issue描述的问题是否真实存在、复现的环境和步骤、对应的证据链（文件名/代码行数/分析）
- Plan：按SDD的方式，包含设计文档`proposal.md`与执行步骤`tasks.md`，可能存在的风险、需要向用户进一步追问的问题。
- Goal：执行过程中的进展。例如PR相关的Metadata（`commit`与`branch`），以及每轮Loop后完成了哪些步骤，有哪些步骤本次无法完成，交付的Artifact的文件名/路径/diff有哪些。
- Test：验收的判定标准，满足什么条件就能判定修复完毕。

## Agent Sandbox

### 有没有了解过Agent Sandbox的实现？讲讲阿里OpenSandbox的架构

运行时：
- `runc`：

### Sandbox的方案有哪些？

- Docker容器：最主流的方案（例如NanoClaw、Gemini CLI），隔离性好，生态成熟，镜像管理方便。
- gVisor/Firecracker：轻量的虚拟化方案，启动速度快（毫秒级），适合需要频繁创建和销毁Sandbox的场景。
- WebAssembly：适用于浏览器端和Serverless场景，但是目前对系统调用的支持还不完善。
- 纯函数式环境(Nix)：通过声明式的环境定义，确保每次执行的环境完全一致。

TODO：Cloudflare沙箱？？？？gVisor、FireCracker的原理

## Agent Evolve

### SkillOpt

原有的Skills自沉淀通常根据单条Trace，一次性重写整个Skills。SkillOpt以Batch进行分析，每次有限条Skills编辑指令，使用验证集做回测。

SkillOpt-sleep的流程是：
1. 对外以Skills的能力，提供了一个Shell脚本用于触发SkillOpt流水线。
2. Harvest：从Agent Runtime中抽取最近一段时间内的Agent Trace，提取结构化信息并按规则筛选高质量对话，得到`SessionDigest`。
    - 排除低质量Trace，例如子Agent的Trace、仅包含斜杠指令的Trace、Agent框架自行发起的Trace(上下文压缩/Memory沉淀)、会话Turn数量过少的Trace
    - `SessionDigest`包含：
        - Metadata：SessionID、项目根目录、Git分支名
        - 对话记录：User Prompt、最后五条Assistant记录、工具使用记录、文件更改情况
        - Trace执行结果：维护了一套情感词汇表，分为积极(`thanks`/`perfect`/`fixed`/`works`)和消极(`broken`/`wrong`/`not working`/`error again`)，通过子串匹配对Trace是否满足任务需求做预分类。
3. Mine：根据SessionDigest抽取有重复执行价值的任务，得到`TaskRecord`，拆成训练集和评测集，以Batch为基本单位。
    - TaskRecord包含：
        - `intent`：可复用的任务描述
        - `checks`：检查指标，包含`contains`/`not_contains`/`regex`/`tool_called`
        - `rubric`：用自然语言描述答案需要满足的条件
4. Replay：使用Agent Runtime提供的沙盒模式对训练集的Batch做回测，输出硬分数/软分数，得到`ReplayResult`
5. Consolidate：筛选出训练集的Bad Case，在原有Skills的基础上追加一部分可编辑区域，交给LLM生成Skill的编辑命令(<=4)。如果在评测集上的指标有提高则保留更改，反之则回滚。

## Agent Eval

## Agent Memory

### 长短期Memory的存储方案是什么？

短期记忆：
- 内存：用于单机测试场景
- 文件 & Redis：使用`grep`或键值对，当场召回字符串。单用户量不成问题，`1MB`空间即可容纳1M字符；

长期记忆：
- ElasticSearch & Neo4j：倒排索引`GIN`+`BM25` + 图数据库做图搜索
- 向量数据库：`原文文本`+`摘要文本`+`Metadata(Tag、时间等等)`+`原文向量`+`摘要向量(容易召回)`
- 分布式存储：用于亿级用户量，需要用到分布式存储，目前主流的方案是`Redis混合数据库`与`LevelDB磁盘数据库`混合使用。

### Memory的种类有哪些？长短期记忆/分层记忆是如何实现的？如何为长程任务设计Memory？

> 注：以下内容参考自2025年12月的Memory综述[《Memory in the Age of AI Agents: A Survey》](https://arxiv.org/html/2512.13564v2)。

- **短期记忆（工作记忆）**：在单个Session中受上下文窗口长度、注意力稀释等问题，而创建的临时工作区，表示Agent现在正在思考什么。
	- 单轮工作记忆：Agent Loop的单轮Turn可能会接受大量的输入，需要事先对原始输入做过滤和压缩，从而减少输入的Token数量。例如Skill Fork模式、历史Tool结果暂存到VFS，都是用到了上下文卸载的思想。
	- 多轮工作记忆：在长程任务中维护任务状态和历史相关信息。类似于`todo`工具的思想，将总任务拆分成多层次的子任务，子任务活跃时就详细展开，子任务完成后就压缩成简洁的摘要。给定时刻$t$的多轮工作记忆$x_t$和状态$s_t$，业界通常采用$x_{t+1} = f(x_{t}, s_t)$的方式做RNN风格的更新。为了避免RNN风格的语义损失风险，现在也有$y_{t+1} = f(y_{t-k}, y_{y-k+1}, y_{y-k+2}, \cdots, y_{t}, s_{t})$的Map-Reduce风格。
- **长期记忆 - 事实记忆**：记录用户信息和环境状态，整理成时间线。保证Agent执行任务时的连贯性，防止Agent出现目标偏移的问题。
	- Trace保留任务指令的输入、环境状态、输出结果的映射关系。
	- Strategy从Trace中提取通用的执行流程，分析规律，提高其它任务的泛化能力，对无用的思考分支做剪枝优化。
	- Skill从Strategy中封装通用的执行能力，汇总成模块化的技能。
	- 实际的Memory经常会混合召回以上信息，取决于各家Memory的具体代码实现。
	- 多轮工作记忆之间还可以构建成树状或图状的关系。
- **长期记忆 - 经验记忆**：Agent提取过往Trace，总结成功和失败的经验。

### 如何做Memory压缩？

对于Memory数据库：
- **记忆去重**：尝试添加新Memory时，首先召回TopK条Memory，由LLM判断是否重复。空闲时也可执行Embedding + KMeans聚类，尝试合并一个Cluster中的Memory。
- **记忆消岐**：在线或近线做消岐，推荐只做软删除（只追加Timeline）而非硬删除导致丢失历史信息。
- **记忆淘汰**：根据上次更新时间计算新鲜度，根据召回频率计算LRU/LFU，根据LLM得到重要程度，综合计算淘汰分数归类成不同的等级（`hot->cold->archived->deleted`），默认只选用`hot`做Memory召回。

对于单个Session：
- `messages[-n:]`滑动窗口 + Memory数据库召回。
- 超过上下文阈值时做被动压缩，及时对篇幅较长的部分（例如工具返回结果）进行上下文卸载做主动压缩。

### TencentDB-Agent-Memory的原理是什么？

[TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)是**腾讯-腾讯云**开源的一个Agent Memory中间件。

存储过程：
1. **Level0-Trace级别**：提取Trace，保存到Level0数据库(附带向量/倒排索引)，当用户介入次数>=5时push到Level1队列
2. **Level1-Memory级别**：对Trace的`messages`切成`[0:10],[11:20],...`的子`messages`，分别调用LLM，提取以下记忆写入到Level1数据库(附带向量/倒排索引)：
    - 个性化记忆`persona`：用户的稳定属性、偏好、技能、价值观、习惯
    - 事件记忆`episodic`：`用户在某时某地的动作、决定、结果是
    - 指令记忆`instruction`：用户提出的长期行为规则、格式偏好、语气控制等要求。
    - 每条记忆`memory`都包含优先级、置信度、信源引用`message_id[]`、对话情景`scene`(话题转变/目标改变)
3. **Level2-Scene级别**：为每个对话场景`scene`维护一个Level2长期记忆`MEMORY.md`，内含总结摘要`summary`、热度`hot`、用户特征/偏好/演变轨迹、隐形信号、矛盾点。对于给定`scene`的新`memory`，注入到TencentDB-Agent-Memory的轻量级Agent运行时中，对原有的`scene`做CRUD的工具调用。若`scene`数量`>=15`则跨`scene`合并。`hot`表示当前Skills被编辑的次数，用于召回排序，越高越好。
4. **Level3-Persona级别**：提取`Scene`之间的共同规律（长期偏好、决策逻辑、轨迹涌现特征），编辑`persona.md`

召回过程：
1. 用户每次提问时，Level1追加到User Input，Level2 & Level3追加到System Prompt：
    - **Level1-Memory级别**：BM25倒排+向量召回，过RRF融合，筛选出前5个
    - **Level2-Scene级别**：读取`scene`全量索引，格式化成Markdown
    - **Level3-Persona级别**：全量注入`persona.md`
2. 为Agent提供Level1的检索工具，给定`query`/`type`/`limit`/`scene`入参，做BM25倒排+向量召回+RRF+截断

### OpenViking的原理是什么？

[OpenVIking](https://github.com/volcengine/OpenViking)是**字节-火山引擎**开源的一个Agent Memory中间件，按照Memory概括等级从低到高分为L2/L1/L0。

存储过程：
1. 提取Trace，创建`viking://user/<USER>/sessions/{SESSION}`根目录，按照`./history/<ARCHIVE>/`进行切Chunk存档，发送到第2步的任务队列。

| 文件               | 级别         | 含义                                               |
| :--------------- | :--------- | :----------------------------------------------- |
| `messages.jsonl` | L2         | 当前Chunk的原始消息                                     |
| `.meta.json`     | Metadata   | 当前Chunk的Memory抽取Metadata：队列任务、归档状态、Token消耗量等统计信息 |
| `.overview.md`   | L1         | Session的标题、目标主题、待办事项、事实、资源、错误与修复方案。              |
| `.abstract.md`   | L1         | 从`.overview.md`提取满足`/^.*?:.*$/`格式的键值对            |
2. 以`viking://user/<USER>/memories/`为根目录。`query`工具负责通过VikingFS提供的Sparse Embedding + Dense Embedding能力，召回根目录中的`preferences`/`entities`/`cases`。事先以本次归档的`messages`作为查询字符串，调用该`query`工具并将结果注入到Context，使用ReAct创建若干条针对Memory的操作命令，从而提取和更新Memory。更改记录保存在`memory_diff.json`中。

| 记忆类型              | 级别  | 路径               | 内容含义                                  |
| ----------------- | --- | ---------------- | ------------------------------------- |
| `entities.md`     | L2  | `./entities`     | 描述实体（人物/组织/地点/产品）的名称、类别、评价结论以及证据文本    |
| `profile.md`      | L2  | `./`             | 用户的职业角色、工作范围、沟通风格、习惯喜好                |
| `cases.md`        | L2  | `./cases`        | 可复用的案例/任务的名称、意图、效果边界、成功条件。            |
| `events.md`       | L2  | `./events`       | 任务对应的事件日志以及总结摘要                       |
| `experiences.md`  | L2  | `./experiences`  | 某个任务的情景、成功方法、错误反思                     |
| `identity.md`     | L2  | `./events`       | Agent的名称、类型、性格、自我介绍                   |
| `preferences.md`  | L2  | `./preference`   | 用户偏好，例如工作流/代码风格/工具链/日常生活              |
| `skills.md`       | L2  | `./skills`       | Skill的名称、使用次数、推荐场景、依赖项、常见失败原因、建议      |
| `soul.md`         | L2  | `./`             | Agent的价值观、边界规则、沟通风格                   |
| `tools.md`        | L2  | `./tools`        | 工具调用的记录、成功率、使用时机、最佳实参、常见失败原因、建议       |
| `trajectories.md` | L2  | `./trajectories` | 有重复执行价值的任务，及其操作意图、前提条件、执行过程、验收标准Trace |

召回过程：
1. 使用用户`messages[-1]`做显式召回，或`.overview.md[:30000]` + `messages[-5:]`做意图召回，得到`query`字符串并发起召回请求。
2. **首次召回**：查找L0/L1层记忆。做Dense Embedding + Sparse Embedding召回，得到10个可能相关的目录，使用Rerank做重排得到每个目录的权重分数$x_1$，放入优先队列中做BFS，对L2文档做Dense Embedding + Sparse Embedding得到权重分数$x_2$。记L2文档的总访问量为$n$，上次访问距离了$t$天，是否是其它用户的记忆$\mathbb{1}_{others}$，按照$\mathcal{L}_1 = \alpha \cdot x_1 + (1-\alpha)\cdot x_2 + \beta\cdot\sigma(\log{(1+h)}\times e^{-kt}) - \gamma\cdot\mathbb{1}_{\mathrm{others}}$对L2文档排序。
3. **最终召回**：对Query进行改写，对**首次召回**的L2文档按桶分类，两者做笛卡尔积，重复**首次召回**的操作得到$\mathcal{L}_2$及其**最终召回**的L2文档。每次召回都有一个Token预算，外层贪心地注入$\mathcal{L}$分数更大的记忆，内层贪心地保证单条记忆不能超过总Token预算值的一半，如果超过了则按顺序`full->overview->abstract->uri`依次降级。最终跨Agent Trace Turn去重后按记忆类型分桶取前几名，防止一种记忆类型垄断召回结果，防止同一条记忆在Agent Trace Turn中被多次召回浪费上下文。

首次召回作为索引，缩小后续的召回范围。最终召回使用Query改写召回更符合语义的记忆，保证记忆经过去重，且记忆种类分布均匀。**两者缺一不可**。

> 注：Dense Embedding即最常见的Embedding，也就是将`string query, document[]`都输入到Embedding模型中得到`float[]`，做相似度匹配的向量召回。Sparse Embedding将`string query, document[]`都输入到TF-IDF/BM25中，计算各个词的得分作为Sparse Embedding得到类`one-hot`的`float[]`，做相似度匹配的向量召回。

## Agent Framework & Harness

### 你平时用过哪些AI工具？

- IDE：Codex、Claude Code、OpenCode、OhMyPi
- API：cc-switch、Magpie
- Skill：SkillsManager
- Session：AgentsView
- Memory：TencentDB-agent-memory、OpenViking
- Agent Teams：Multica、Orca
- Eval：Langfuse

### 你了解过哪些Agent开发框架？

- 基建：LangChain、Spring AI
- 工作流：N8N、Dify、LangGraph
- ReAct：Spring AI Alibaba
- Agent：DeepAgents、AgentScope、OpenCode、Pi
- Team：Multica、CrewAI
- SDK：OpenAI Agents SDK、Qoder Agent SDK
- 阿里内部：
	- iFlow-agent(类似于DeepAgents)、LangHub(类似于LangChain)、IdeaLab(类似于Dify)。

### LangChain/LangGraph/DeepAgents的区别是什么？

LangChain/LangGraph/DeepAgents都是同一个组织开源的项目。

**LangChain**：把大模型编排成一条链，链上可以有分支，运行起来是一个线性的有向无环图。适合开发面向过程的任务，例如RAG。
- LangChain的问题在于，它的想法是好的：把代码细节通过抽象封装起来，用更少的代码来实现相同的功能，但是经常在抽象之上再使用抽象，导致理解和调试起来难度很大。例如Prompt模版，大多数的Agent都是直接使用`f-string`或者现成的模版引擎（例如`Jinja2`）；但是在LangChain里面，我们有`BaseMessagePromptTemplate`作为基类，继承一个`BaseMessageStringPromptTemplate`专门用于字符串Prompt模版，然后针对`system`、`user`、`model`的回答分别继承了`SystemMessagePromptTemplate`、`HumanMessagePromptTemplate`、`AIMessagePromptTemplate`。
- 一个Chain会包含以下环节：首先是`PromptTemplate`节点做模板替换构建Prompt，如果涉及到RAG则还有`Retriever`节点，输入到`Model`节点中请求LLM，最后交给`OutputParser`节点做格式化输出。这中间还可以增加一些`Runnable`或`RunnableParallel`执行自定义流程。
- LangChain社区之前对`可观测性`、`Flux流式响应`这些功能的支持也很不理想。

**LangGraph**：把大模型编排成一张图，图上可以有分支，可以有循环，运行起来是一个很灵活的状态机。适合开发复杂的Agent工作流，比如多智能体协作。
- LangGraph引入了全局状态的概念，每个节点在触发时都可以进行更改，例如对话历史`messages[]`、对话摘要`summary`、当前Session中的用户信息`userId`/订单编号`orderId`。这同时也是缺点，把所有的信息都塞到全局状态里也不容易管理。
- LangGraph天生支持并行地计算节点。在LangChain中，我们需要手动调用`RunnableParallel`来声明节点才可以并行计算；而LangGraph可以自动检测图中的依赖关系，只要没有依赖关系，就能自动并行地计算节点。
- 但是LangChain依然需要硬编码执行流程。后来的框架（例如`PyDanticAI`、`DeepAgents`）允许LLM自主规划。

**DeepAgents**：让大模型自主规划，把执行流程写入到`TASK`中，然后进入到ReAct循环。开发者要做的是Harness Engineering，多考虑如何给LLM设计MCP工具。

### 什么情况下需要自己造一个Agent框架的轮子？

造Agent框架轮子的原因：
- 部署到生产环境后QPS变大，需要砍掉无关的功能做性能优化。例如阿里的`iflow-agent`框架集成了企业微信Gateway、Redis定时任务等功能，导致单机性能非常差(`<=40QPS)。
- 业务逻辑高度定制化，与通用框架的设计偏差很大。比如Agent通过SSE立即返回分析结果，异步执行分析结果中的调优操作并记录日志，这个功能无法使用`iflow-agent`自带的Agent机制实现，需要在Controller做Workflow编排。

### 长程Harness框架怎么做？介绍一下DeerFlow框架

[DeerFlow](https://github.com/bytedance/deer-flow/tree/main)是字节开源的一个针对长程任务（Long Horizon）的Harness框架。可以按照`全局架构->Agent编排->单Agent稳定性`的顺序讲解。

它接收Next.js WebUI、Channel、SDK传入的请求，经过Nginx做均衡负载，经过FastAPI做身份认证，最后接入Agent的编排层。这里主要介绍编排层是如何实现的。

1. 用户创建一个会话`Thread`(`ThreadState`)后，每次向Agent发送的一个任务指令对应着一个`Run`，`Run`会交由协程池`asyncio.Task[]`中的一个`Worker`运行。
	- 前端生成幂等键，防止`用户双击按钮`/`浏览器自动重试`/`网络断开重连`导致发送重复请求。
	- 通过哈希表`dict[str, RunRecord]`，使用`asyncio.Lock`加锁保护，处理同线程、不同协程的重复任务创建请求。
	- 通过数据库唯一主键，处理跨线程、不通过协程的重复任务创建请求。
	- 通过数据库唯一索引`(thread_id, status="pending"/"running")`，保证一个Thread在任意时刻只存在一个活跃的`Run`（即`status="pending"/"running"`）。非活跃`Run`包括`status="success"/"error"/“cancelled”`。
	- 通过数据库事务与`SELECT ... FOR UPDATE`锁定读，保证`中断旧Run，创建新Run`是原子性的，而且防止两个事务同时并发替换同一个`RUN`。
	- 通过数据库CAS（即`UPDATE ... WHERE status="..."`），防止取消的`Run`复活。例如用户提交任务后立即取消，于是框架把`Run`的状态设置为`"pending"->"cancelled"`。一段时间后Worker分配完毕，框架尝试`UPDATE "pending" -> "running"`发现失败。如果没有CAS，那么`Run`就非预期地复活了。
	- 通过数据库字段，实现Worker的租约，防止僵尸Worker写回`Run`状态。
	- 内部维护了`Thread`的读写锁，禁止关键操作并发执行。例如`Thread`在`status=running`时就不能同时执行`branch`/`delete`操作。
2. `Worker`根据本次`Run`配置，通过`langchain.agents.create_agent(...)`创建Agent实例。DeerFlow提供了主Agent（Lead Agent）、`general-purpose`通用子Agent、`bash`命令执行子Agent的配置。
	- 主Agent的内置Tool：
		- 网络（`web_search`/`web_fetch`/`image_search`）
		- 文件（`ls`/`read_file`/`glob`/`grep`）
		- 命令（`bash`，可配置Sandbox实现、可启用Hot Bash模式(即绕过Sandbox在宿主机中执行bash)）
		- 记忆（`memory_search`/`memory_add`/`memory_update`/`memory_delete`，可配置Memory实现）
		- 代办（`write_todos`，需开启`is_plan_mode=true`）
		- DeerFlow（`present_files`交付文件、`list_upload_files`查看上传文件、`ask_clarification`请求用户补充信息、`view_image`调用VLM解释图片、`list/cancel_background_task`执行MCP后台任务、`skill_manage`Skill自进化、`invoke_acp_agent`调用其它Agent运行时、`task`子Agent(需要开启`subagent_enabled=true`)、`batch_task`/`batch_status`/`cancel_batch`*Durable SubAgent Batch*、`setup/update_agent`专用于*Bootstrap Agent*）。
	- 主Agent的内置Skills。每个Skills都有相关的Tool清单，取近期加载Skills的滑动窗口，将工具清单动态的加入到Agent中，保证多个Skills协同工作。为了避免Tool无限膨胀，故引入滑动窗口机制。
		- `deep-research`：通用网络深度调研
		- `systematic-literature-review`：系统性的arXiv学术论文综述
		- `academic-paper-review`：学术论文稍高
		- `github-deep-research`：Github仓库分析
		- `data-analysis`：Excel/CSV的Python数据分析
		- `chart-visualization`：数据可视化为Node.js图表
		- `consulting-analysis`：咨询公司级研究报告
		- `code-documentation`：生成代码仓库文档
		- `frontend-design`：前端设计
		- `ppt-generation`：生成PPT
		- `image-generation`：根据文本生成图片
		- `video-generation`：根据文本与图片调用VLM生成视频
		- `podcast-generation`：专业文本转换为博客演讲稿
		- `skill-creator`：创建与更改Skills
		- `skill-reviewer`：只读审查Skills
		- `bootstrap`：与用户进行交流，创建Agent的`SOUL.md`
	- 主Agent的内置Middleware：
		1. 安全：
			- `InputSanitizationMiddleware`/`ToolResultSanitizationMiddleware`：对用户输入/工具返回的`<>`做HTML转义，防止伪造`<system-reminder>`之类的标签。
			- `GuardrailMiddleware`：根据Agent权限拦截Tool调用，防止外界恶意伪造Tool调用。例如普通用户无法调用`update_agent`工具。
			- `SandboxAuditMiddleware`：审计沙盒中的`bash`工具调用。命令不得为空，不得过长，不得包含`\0`。用正则表达式匹配并阻断`rm`/`dd`/`eval`/`base64 -d`等高危命令。
			- `SystemMessageCoalescingMiddleware`：OpenAI允许`messages`包含多个`role="system"`，为防止其它厂商不兼容，故合并成一个System Prompt。
		2. 单Agent稳定性：
			- `ReadBeforeWriteMiddleware`：强制要求更改文件前必须先读取文件，且读取文件时会缓存文件Hash，在更改前保证Hash值不变。
			- `ToolOutputBudgetMiddleware`：如果工具调用返回的结果过长，则只返回头尾采样，完整结果通过`read_file`分段读取。
			- `DanglingToolCallMiddleware`：如果工具尚未执行完成就被打断，导致缺少`Message("tool", tool_call_id=...)`，则补一个合成的`Message("tool", tool_call_id=..., message="Error")`。
			- `ToolProgressMiddleware`：检测同一工具多次重复调用，是否连续返回空结果/相同结果。出现的次数越多，策略按`正常->警告->中断`演进，警告指的是用Reminder提醒Agent不要在调用工具时陷入死循环。
			- `LLMErrorHandlingMiddleware`：如果LLM API调用失败（连接失败或HTTP 429），则默认随机抖动+指数退避重试3次，若仍然失败则打开熔断器，熔断器全局每60秒发送一个试探请求，若成功则关闭熔断器。
			- `DeerFlowSummarizationMiddleware`：上下文长度达到阈值时压缩，`messages = LLM(messages) + messages[-5:]`。
			- `SubagentLimitMiddleware`/`TokenBudgetMiddleware`：限制子Agent和Token使用量，即将到达阈值时通过Reminder提醒Agent。
		3. Skill & Memory & Todo
			- `DynamicContextMiddleware`：在Context注入Memory和当前时间。
			- `SkillActivationMiddleware`/`SkillToolPolicyMiddleware`：加载Skill，及其`frontmatter`中允许使用的工具。
			- `TodoMiddleware`：提供`write_todos`工具。如果Agent结束Loop，但Todo未全部完成，则主动发起请求提醒Agent。最多提醒两次，防止Agent无法完成某项任务而死循环。
			- `MemoryMiddleware`：Agent Loop结束后，把`messages[]`放入异步队列用于提取Memory。
	- Agent包括Prompt/LLM模型/Tool组限制/Skill白名单/允许使用的子Agent类型/自定义Middleware/checkpointer/store。调用`agent.astream()`执行图。如果Thread存在Goal，还会运行Goal Evaluator，若Eval存在问题(`satisfied=false`)，则生成得到Continuation，再次执行`agent.astream(continuation_input)`。Worker获取`agent.astream() -> AsyncIterator`，通过`async for ...`消费LangGraph的事件流，通过DeerFlow的`StreamBridge`模块推送到前端。
	- 主Agent只负责规划执行流程——通过`task`工具创建子Agent并发地执行任务，并验证其输出的结论，必要时亲自下场检验结论冲突之处。子Agent移除了`task`工具防止再次创建子Agent，移除了`ask_clarification`工具防止直接向用户提问，移除了`present_files`防止交付文件，令`checkpointer=false`不支持恢复。一次LLM Call相应最多创建3个子Agent，一个主Agent最多创建6个子Agent，每个Worker最多并发执行3个子Agent，任务队列长度为64。
```json
{
	"prompt": "分析worker.py中的Run执行流程",
	"subagent_type": "general-purpose",
	"description": "分析Run Worker",
	"context_mode": "isolated",
	"acceptance_criteria": [
		"必须说明Agent如何创建",
		"必须给出关键源码路径"
	]
}
```
3. 执行完毕后，如果设置了`/goal`模式，接下来经过一个评估器。
	- 如果CheckPoint还有`pending_writes`，或者`messages[-1]`不是来自`assistant`的，则输出`"blocker": "failed"`。
	- 对LLM发起单次调用，在System Prompt中设定角色为，User Input只包含`messages[-20:]`中的`user`和`assistant`的非思考部分，不包含`tool`和`middleware`私有消息，上下文按`user_input[:12000]`截断。
	- `"blocker": "none"`：目标已完成。故完成执行，并清除Goal。
	- `"blocker": "goal_not_met_yet"`：任务未完成，允许Agent继续执行。故继续执行Goal。
	- `"blocker": "missing_evidence"`：主Agent的一家之词表意模糊，无法判断是否完全实现了全部Goal。保险起见暂停Goal，防止重复执行任务造成非幂等性的副作用，不过这样做确实会影响用户体验。
	- `"blocker": "needs_user_input"`：等待用户确认需求或信息。故中断Goal。
	- `"blocker": "external_wait"`：等待外部系统。故中断Goal。
	- `"blocker": "run_failed"`：Agent Turn运行失败，或Checkpoint保存失败。故中断Goal。
4. 如果判定Agent继续执行，则构建Continuation注入到主Agent上下文中，包含Goal和Evaluator结果。
5. 执行完毕后对`Thread`管理的文件夹做`os.walk()`扫描文件快照，统计Agent执行前后的差分情况（`symlink_created`/`created`/`modified`/`deleted`），作为交付文件。

`present_files`工具调用DeerFlow的`RunJournal`模块。

### 介绍一下DeepSeek Harness

DeepAgents使用底层的LangGraph作为编排框架。类似的，DeepSeek Harness使用Cordis作为编排框架。我的使用体验是，这两者在设计理念上有很大的不同。
- LangGraph有两种编排方式。第一种是手动创建图和边，编排DAG，整个图共享一个字典`State`作为全局状态；第二种是按照Hook的事件，把对应的Middleware编排成串行责任链，做日志、审核、数据格式化。
- Cordis的理念是“一切皆插件”。MCP工具可以是插件，前端统计看板可以是插件，Agent Loop本身也可以是插件。
  一个插件启用时会申请资源，然后向`ctx`注册插件功能，卸载时会执行析构函数去释放资源。对于服务插件来说DeepSeek Harness支持定义和实现的解耦——定义的抽象类作为Definition，继承的实现类作为Provider，下游消费者只需引用抽象类就能实现依赖注入。Cordis有三种编排方式，第一种是在插件内部的`inject: string[]`中声明引用其它插件，在插件代码内调用其它插件，Cordis会解析它们之间的依赖关系，并自动构建一个DAG，当插件发生热加载时，就把下游受影响的插件一并热加载。第二种是按照订阅者模式的Channel名称，把对应的`ctx.on()`事件监听回调函数编排成串行责任链或并行图，这一点类似于Spring AOP对弱共性做解耦，Cordis也通过订阅者模式做解耦。

我曾经做过一个DeepSeek Harness的插件，主要是辅助我科研用，去自动整理我和Agent对话过程中提到的一些论文和Idea。监听`ctx.on("session/event")`事件，后台异步维护本次会话中的论文和Idea，Emit一个`ctx.on("paper/update")`事件存储到SQLite中。 后来发现市面上的文献管理软件都跟进了这些功能，而且比我做的还完善，比如我现在用的是Zotero MCP，这个插件就没有继续做下去。

### SSE/WebSocket/WebRTC/StreamableHTTP在流式传输上的区别是什么？流式输出的时候有没有遇到过什么坑？

- SSE是单工通信，只需在HTTP 1.1及以上版本的协议中声明`Content-Type: text/event-stream`即可，本质上是一个永不主动结束的Response。
- WebSocket是双工通信，主要用于中途打断Agent的场景。

1. Chrome/Firefox规定：在同一个域名下，HTTP 1.1的每个SSE都占用了一个TCP，最大连接数为`6`。如果用户开了`>6`个标签页，那么连接池资源会被耗尽，SSE被长时间阻塞而导致长时间刷不出Token。后来HTTP 2.0同通过多路复用解决了这个问题，双方可以通过协商决定最大连接数，默认为`100`，理论值无穷大。
2. WebSocket是通过HTTP的`Upgrade: websocket`实现的，对于一些老旧的WAF/CDN来说，有可能会被拦截，兼容性较差。

### LLM网关的作用是什么？

- 网关的通用能力：统一鉴权、限流/配额、日志追踪、负载均衡/故障转移、输入输出内容安全校验。
- 意图识别，根据任务难度自适应路由到LLM，节省Token成本。

### Harness现在为什么朝着轻量化方向发展？

[《HarnessTax: How Much Does the Harness Matter for Coding Agents?》avXiv.2612.05657](https://arxiv.org/abs/2612.05657)
- 相同的模型，不同的Harness：
	- 短任务/长任务的成功率均相同，因此长程Harness是伪命题，厂商模型不必与厂商Harness绑定。
	- 越简单的Harness成本越低，大致为`FreeHand:Pi:Codex:Claude ≈ 0.75:1:2:2.5`。
	- 长程任务需要Harness做好容错，例如加载大量图片需要控制总Token长度，Bash需要超时检测机制。
- Harness组件：
	- 子Agent：主Agent向子Agent传递的信息有损，因此会导致突破规则的Reward Hacking、成本`×10`倍，但成功率不变。
	- 工具集：切换到简单的工具集，成本`×0.7`倍。
	- 工具输出截断策略：成本`规则过滤:预览首:预览首尾 ≈ 1:0.85:0.8`
	- 上下文压缩：甜点区间是伪命题，降低上下文窗口会导致成功率、成本、耗时均恶化，反而从不压缩(1M上下文)能降低时间(`-28%`)却不影响成功率和成本。

[《FREEHAND: The Bitter Lesson Comes to Agent Harnesses》arXiv.2612.02442](https://arxiv.org/abs/2612.02442)
- Harness的工具只有`bash`这一种，上下文`messages[]`实时映射为文件，Agent可以按需对数组中的元素做卸载和总结，相比于由Harness被动触发的、固定阈值的上下文压缩而言，节省成本`-18%`。
- System Prompt：提供了很多内置工具，将`bash`包装成更安全、更易于审计的接口，通过限制决策空间来降低调用错误率与可控性。
	- Gemini CLI：用自然语言规定采用`Research->Plan->Exec`工作流。
	- Codex：用自然语言规定优先`rg`、优先并行、开发Skills。
	- OpenCode：用自然语言规定有限使用专用`read/write`工具，而非`bash`。
	- DeepSeek Harness：用自然语言规定优先开子Agent，用于卸载上下文。
- ShowCase：
	- 使用Computer Use会导致大量的`截图 → 鼠标/键盘操作`循环会话，不如让Agent`编写并执行PyAutoGUI脚本 → 截图`的单轮会话。
	- 使用Read工具会一次性加载完整PDF文件到上下文中，不如让Agent用`pdftotext + grep`筛选内容。
	- 使用Bash工具会导致长任务触发超时，从而被频繁唤醒，不如移除超时限制。
	- 使用大量System Prompt可能会触发模型的SafeGuard，不如使用轻量级System Prompt绕开安全误报。
## IDE

### 如何统计一个项目中AI生成的代码数量？

记录AI编辑的每一个文件名、生成的每一行代码及其Hash，记录当前commit的位置，在远程异步统计后10个commit内Hash完全命中的代码行，优先贪心匹配最近的commit，防止若干通用语句（例如`package com.xxx.xxx;`）导致匹配数量爆炸。最后Git仓库中的每行代码只参与一次匹配，避免重复统计。

以下情况会导致统计失效：
- Agent调用工具，修改文件名
- IDE没有打开整个项目，只是打开单个文件
- Agent绕过自带的`write`工具，通过`bash`工具编辑文件
- Formatter/Linter导致行匹配失效
- `git reset`/`git rebase`

## 算法岗

### LLM后训练的方法有哪些？SFT/RLHF/DPO的定义/优缺点是什么？

- SFT（监督微调，Supervised Fine-Tuning）：用输入输出对进行训练，提升模型在特定任务上的准确性，依赖于交叉熵损失。优点是训练速度快，能稳定收敛。缺点是在其它任务上通常会出现明显的降智。
- PEFT（高效参数微调，Parameter-Efficient Fine-Tuning）：在SFT的基础上，冻结大部分参数，只训练一小部分参数。例如LoRA，它假设模型参数的变化值是一个低秩矩阵，于是可以分解成两个较小矩阵的乘积。优点是训练成本低，能即插即用。缺点是对于复杂推理任务的效果并不好，只适合微调语言风格和输出格式。
	- RLHF（人类反馈强化学习，Reinforcement Learning from Human Feedback）：收集人类对于若干回答的喜好排名，用这些数据训练一个奖励模型来预测人类的偏好，最后用这个奖励模型来训练大模型。优点是让模型学会承认不确定性，提高安全性和人性化程度，缺点是需要大规模人工高质量标注，训练流程长、成本高，不容易收敛，容易出现Reward Hacking问题。
- DPO（直接偏好优化，Direct Preference Optimization）：收集人类对于若干回答的喜好排名，直接微调大模型，更偏向于输出偏好的答案，依赖于分类损失。在SFT和RLHF之间取得了平衡。
- GRPO（群体相对策略优化，Group Relative Policy Optimization）：给定一个Prompt，由大模型生成若干个不同的回答，交给奖励模型打分，以此为依据做DPO。

一般来说，先SFT提高模型回答准确率（快速落地），再RLHF降低模型回答有害率（用于高风险合规场景），最后用DPO来迅速更新模型知识。

### LLM是怎么学会调用工具的？

第一步通过SFT，让LLM知道调用工具的格式。第二步通过RLHF，让LLM知道什么时候该调用什么工具。

# §E HR面

## 校园经历

### 你本科参与过实习吗？

没有。因为我本科期间一直在忙保研相关的事情，卷GPA，打比赛，做志愿活动，所以没有考虑过实习的事情。

### 你当时为什么选择读研？

现在大模型的发展速度非常快，很多公司都在紧跟Agent的潮流，所以我想借读研机会，在提升学历的同时，加深我对大模型的理解，在Agent时代也能保持竞争力。

### 你硕士期间的研究课题是什么？

我硕士期间的研究课题是`视频时序定位`（VTG，Video Temporal Grounding）。

这个领域的时序建模部分，经历了YOLO、DETR、VLM的发展。`[TODO]: 我的具体创新点`

### 你读研期间在学校里的成果有哪些？你读研期间最有成就感的事情是什么？

成果：
1. 受导师委托，参与编辑了机器学习的教材，我是三作。
2. （而且）手里有两篇软著。
3. 现在正在写小论文。

成就感：
1. 我参加了第35届CSP程序设计竞赛，在准备比赛的四个月期间恶补算法知识，最后成功地获得了全国排名前4.02%的成绩。

### 你为什么不选择算法岗？

我觉得AI的竞争已经来到了下半场。上半场大家比拼的是数据、算力、算法；下半场大家开始探索AI的落地应用场景，要落地的话**工程化**是必须走的一步。所以我觉得在Agent时代，开发岗始终是有价值的，这也与我的职业规划相匹配。

### 你为什么不考虑读博？

读博所考虑的课题其实更注重Idea的创建性。我在实习过程中做过一些Agent项目，发现一个Agent应用开发如果要进入到生产的环境的话，其实单单只有Idea是远远不够的，还需要保证高QPS的稳定性这些工程的难题。我在这一过程中意识到了学术界和工程界是有脱节的。我其实更倾向于把一个Agent项目应用到实际的业务中，去应对真实世界的挑战，所以我放弃了读博这条路。

### 你当时为什么没保研到更好的学校？

### 你当时为什么选择了这个组读研？

## 实习规划

### 找实习的目的是什么？

- 暑期实习：**转正**。

### 为什么没有在前司继续实习下去？

- 日常实习：我在前司投递的是日常实习岗位，没有转正机会。那段时间导师又接了个横向，让我尽快回去写本子。
- 暑期实习：我原先的计划就是一直实习到转正答辩的时候，总共四个月的时间。答辩结束后就回到了学校，忙毕业论文的东西。

### 什么时候能入职？

现在。

## 就业意向

### 为什么选择我们公司？

`[TODO]: 应聘游戏部门，被问你平时玩什么游戏，你对游戏的看法是什么？`

因为`XX公司`是很有名的互联网企业之一，我自己也是`XX产品`的用户。周围的师兄师姐也有不少人最后选择了这家公司，他们反馈说这里的技术能力和团队氛围都很好。如果有机会能入职贵公司的话，我希望能在这里得到成长，为部门贡献有价值的产出。

### 找实习/工作，你选Offer会关注哪些方面？

1. 团队的技术实力。希望能和同事之间互相交流和学习。
2. 团队氛围（凝聚力）。大家能为了一个共同的目标一起工作，我也希望能在这样的氛围中产出有价值的成果。

`[TODO]: Base的生活压力`

### 期望Base是哪里？

> 需要根据公司的Base灵活应变，不能生搬硬套！

- **暑期实习**：我对Base地没有明确的要求，主要还是追求转正。

### 转正答辩怎么样？公司给你发Offer/谈薪了吗？



### 其它面试进展怎么样？还有其它Offer吗？


### 你的职业规划是什么样的？你为了你的职业规划，现在付出了哪些努力？

后台岗位：
- 了解到这边会涉及到高并发、外部支付的状态处理。大厂在这方面有着充足的技术积累，在技术上的吸引力是很强的，**争取转正机会**。

内容审核岗位：
- 我第一段实习参与的就是**网站备案**内容审核，这个岗位与我的实习经历很垂直。我希望能在内容审核的这个领域深耕下去，积累架构设计思维和业务经验，**争取转正机会**。

`[TODO]: Agent，中间件, Infra，架构设计思维`

### 为什么选择我们小厂，不去选择大厂？


### 为什么选择我们大厂A部门，不选择大厂B部门？


## 工作表现 & 个人评价

### 你觉得你自己的优点和缺点是什么？你实习的同事和Leader是怎么评价你的？你实习期间最大的收获是什么？

<u>我的优点是/Leader评价我</u>：**对自己负责的工作有责任心，会严谨细致地对待问题**。比如说我在公司负责机器审核的部分，要让机器审核的结果尽量贴近人工结果。我在分析机器审核的Bad Case时，发现有些样本机器审核地没错，错的是人工审核。我就立即想到，人工审核出现错误的问题是否严重，我们部门之前有没有考虑过这个问题，有没有一种自动化的方式能量化问题的严重性。我与我的Leader沟通后，发现我们部门还没有针对这个问题的SOP，于是我就写了一个Python脚本，发现确实存在某些审核人员，在某些规则上的错误率就是很高的，证明了这个问题是存在的，并且能自动输出相关人员的报表。**我的Leader就表扬了我对机器审核这个模块的责任心，会主动关注业务的上下游数据流是否可靠**。

<u>我的缺点是/我实习期间最大的收获是</u>：**第一次实习的时候，我的视角有时只放在纯粹的技术层面，一开始没有这种关注投入产出比的意识**。比如升级SDK的时候，我觉得原有的库表设计会导致升级SDK的人力成本很大，所以我指定了一份方案，能一劳永逸的解决这个问题。但是我的+1对我说，这个升级SDK的需要在很长一段时间内都不可能再发生了，因为这次升级本来就是从公司内部的AK/SK鉴权机制，向OpenAI通用的API Key鉴权机制过渡，所以产出并不高，反而会浪费我的人力成本。我后来反思了一下，+1说的确实对，这件事也让我**有了要关注投入产出比的意识，要关注更广阔的业务视角，才能让我自己有所成长**。

### 你在工作中最想吐槽的事情是什么？

### 现在是二面，你觉得自己上次一面的表现怎么样？

## 开源社区

### 你为Spring AI解决过哪些问题？

> [#5963 - DeepSeek V4 Pro要求`messages`中的`assistant`必须携带`reasoning_content`字段](https://github.com/spring-projects/spring-ai/issues/5963)
> DeepSeek V4 Pro刚发布的时候，DeepSeek对官方的API做了一个Break Change，要求Agent在执行工具调用后，要发起第二次LLM API Call的之前，必须将发起这次工具调用所属的`assistant`信息中的Thinking部分（也就是`reasoning_content`字段）也回填到`messages`数组中，否则就会触发HTTP 400 Bad Request错误。我遇到了这个问题后，发现Issue区也有人遇到了相似的问题，于是我展开了排查，发现Spring AI果然没有回填，因此我提了一个PR用于保存`reasoning_content`并及时回填，于是解决了这个问题，通过了项目Maintainer的审批顺利Merge到了主分支。

### 你给开源社区提PR的动机和流程是什么？难道只是用AI水PR吗，刷履历吗？

首先我一直在使用Spring AI框架，一方面我的主力开发语言是Java，另一方面Spring AI也有Spring这种大名鼎鼎的背书。我平常会做一些自己感兴趣的个人小项目，Spring AI集成了很多模型厂商的SDK、接入了PostgreSQL/Redis的向量数据库实现、还有很多RAG的切Chunk和召回策略。在使用的过程中我有时候会遇到一些问题，例如[[#你为Spring AI解决过哪些问题？]]，我会先到Issues看看有没有人遇到过相同的问题，如果没有的话我就自己创建一个Issue，看一下报错的StackTrace，看看我自己能否解决这个问题，并为社区提一个PR。

在这个过程中我肯定会使用AI来提效。但是我看看有无这个`patch`能否通过单元测试，保证我的`patch`是真的能解决一个真实存在的问题，最后我会对`commit`手工做一次Code Review，看看AI的解决思路是否合理，是否有可维护性，是否有一些代码能简化，是否符合项目命名规范等等。毕竟我得为我提交的代码质量负责嘛。

# 参考文献

| 来源                      | 状态  | 文章标题                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------------------- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 小林Coding                |     | 图解网络-应用层篇-HTTP/3强势来袭                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 小林Coding - 图解MySQL      |     | 前言 - 图解MySQL介绍<br>基础篇 - 执行一条select语句，期间发生了什么<br>基础篇 - MySQL一行记录是怎么存储的<br>索引篇 - 索引常见面试题<br>索引篇 - 从数据页的角度看 B+ 树<br>索引篇 - 为什么 MySQL 采用 B+ 树作为索引<br>索引篇 - MySQL 单表不要超过 2000W 行，靠谱吗<br>索引篇 - 索引失效有哪些<br>索引篇 - `count(*)`和`count(1)`有什么区别，哪个性能最好<br>索引篇 - MySQL 分页有什么性能问题，怎么优化<br>事务篇 - 事务隔离级别是怎么实现的<br>事务篇 - MySQL可重复读隔离级别，完全解决幻读了吗<br>锁篇 - MySQL有哪些锁<br>锁篇 - MySQL是怎么加锁的<br>锁篇 - update没加索引会锁全表<br>锁篇 - MySQL记录锁+间隙锁可以防止删除操作而导致的幻读吗<br>锁篇 - MySQL 死锁了，怎么办<br>锁篇 - 字节面试：加了什么锁，导致死锁的<br>日志篇 - MySQL日志：undo log、redo log、binlog有什么用<br>内存篇 - 揭开 Buffer Pool 的面纱<br>架构篇 - MySQL架构是怎样的？                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 小林Coding - 图解Redis      | ✅   | 前言 - 图解Redis介绍<br>基础篇 - 什么是Redis<br>数据类型篇 - Redis数据结构<br>数据类型篇 - Redis常见数据类型和应用场景<br>持久化篇 - AOF持久化是怎么实现的<br>持久化篇 - RDB快照是怎么实现的<br>持久化篇 - Redis大Key对持久化有什么影响<br>功能篇 - Redis过期删除策略和内存淘汰策略有什么区别<br>功能篇 - 多节点争抢资源，Redis分布式锁是怎么实现的<br>高可用篇 - 主从复制是怎么实现的<br>高可用篇 - 为什么要有哨兵<br>高可用篇 - 为什么要有cluster集群<br>高可用篇 - 如何保证Redis分布式锁的高可用和高性能<br>缓存篇 - 什么是缓存雪崩、击穿、穿透<br>缓存篇 - 数据库和缓存如何保证一致性                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 小林面试笔记 - Agent面试题       | ✅   | [1. 什么是Agent？与大模型有什么本质不同？](https://xiaolinnote.com/ai/agent/1_whatisagent.html)<br>[2. Agent的基本架构由哪些核心组件构成？](https://xiaolinnote.com/ai/agent/2_components.html)<br>[3. Workflow/Agent/Tools这三个的概念和区别介绍一下？](https://xiaolinnote.com/ai/agent/3_workflow_tools.html#%E7%AC%AC%E4%B8%89%E5%B1%82-workflow-%E6%8A%8A%E6%89%80%E6%9C%89%E4%BA%BA%E7%BB%84%E7%BB%87%E8%B5%B7%E6%9D%A5%E7%9A%84%E6%80%BB%E6%8C%87%E6%8C%A5)<br>[4. 了解哪些其他的Agent设计范式？Agent和Workflow的区别是什么？](https://xiaolinnote.com/ai/agent/4_patterns.html)<br>[5. Agent推理模式有哪些？ReAct是啥？具体是怎么实现的？](https://xiaolinnote.com/ai/agent/5_react.html)<br>[6. ReAct、Plan-and-Execute、Reflection三种范式有什么核心区别？实际项目中该如何选型？](https://xiaolinnote.com/ai/agent/6_three_patterns.html)<br>[7. 复杂任务怎么做的任务拆分？为什么要拆分？效果如何提升？](https://xiaolinnote.com/ai/agent/7_tasksplit.html)<br>[8. 请你介绍一下 AI Agent 的记忆机制，并说明在实际开发中应该如何设计记忆模块？](https://xiaolinnote.com/ai/agent/8_memory.html)<br>[9. Agent的长短期记忆系统怎么做的？记忆是怎么存的？粒度是多少？怎么用的？](https://xiaolinnote.com/ai/agent/9_memory_storage.html)<br>[10. 什么是Multi-Agent？](https://xiaolinnote.com/ai/agent/10_multiagent.html)<br>[11. 说说Single-Agent和Multi-Agent的设计方案？](https://xiaolinnote.com/ai/agent/11_single_multi.html#%F0%9F%8E%AF-%E9%9D%A2%E8%AF%95%E6%80%BB%E7%BB%93)<br>[12. Agent记忆压缩通常有哪些方法？](https://xiaolinnote.com/ai/agent/12_memcompress.html#%E5%9B%9B%E7%A7%8D%E6%96%B9%E6%B3%95%E7%9A%84%E5%85%B3%E7%B3%BB%E6%A2%B3%E7%90%86)<br>[13. 在工程实践中，为什么有时候选择手搓Agent，而不是直接用成熟框架？](https://xiaolinnote.com/ai/agent/13_handcode.html)<br>[14. 如何赋予LLM规划能力？](https://xiaolinnote.com/ai/agent/14_planning.html)<br>[15. 讲讲Agent的反思机制？为什么要用反思？具体怎么实现？](https://xiaolinnote.com/ai/agent/15_reflection.html)<br>[16. 如何设计多Agent的协作与动态切换机制？](https://xiaolinnote.com/ai/agent/16_collab.html)                                                                                               |
| 小林面试笔记 - RAG面试题         | ✅   | [1. 什么是RAG？详细描述一个完整RAG系统的详细工作流程？](https://xiaolinnote.com/ai/rag/1_whatisrag.html)<br>[2. 大模型的RAG主要用来解决什么问题？](https://xiaolinnote.com/ai/rag/2_rag_problems.html)<br>[3. 相比直接微调LLM，RAG解决了什么问题？微调和RAG各自的优劣势是什么？](https://xiaolinnote.com/ai/rag/3_rag_vs_finetune.html)<br>[4. RAG中的文档是怎么存的？粒度是多大？详细说说文档切割（Chunking）策略？](https://xiaolinnote.com/ai/rag/4_chunking.html)<br>[5. 怎么规避语义被切割掉的问题？](https://xiaolinnote.com/ai/rag/5_semantic_cuts.html)<br>[6. 在RAG中Embedding究竟是什么？如何选择和评估一个Embedding模型？](https://xiaolinnote.com/ai/rag/6_embedding.html)<br>[7. Embedding有哪几种算法你了解过吗？](https://xiaolinnote.com/ai/rag/7_embedding_algos.html)<br>[8. 什么是向量数据库？有没有做过向量数据库的对比选型？](https://xiaolinnote.com/ai/rag/8_vectordb.html)<br>[9. 讲讲你用的向量数据库？数据量级是多大？性能如何？遇到过性能瓶颈吗？](https://xiaolinnote.com/ai/rag/9_vectordb_practice.html)<br>[10. 你使用RAG给大模型一个输入，系统是怎样的工作流程？](https://xiaolinnote.com/ai/rag/10_online_workflow.html)<br>[11. 请你介绍一下向量检索和关键词检索的区别？](https://xiaolinnote.com/ai/rag/11_retrieval_types.html)<br>[12. 如何润色用户的Query（Query Rewrite）？目的是什么？](https://xiaolinnote.com/ai/rag/12_query_rewrite.html)<br>[13. 什么是多路召回？具体怎么做？](https://xiaolinnote.com/ai/rag/13_multi_retrieval.html)<br>[14. RAG检索优化策略有哪些？](https://xiaolinnote.com/ai/rag/14_retrieval_opt.html)<br>[15. 了解哪些更复杂的RAG范式？](https://xiaolinnote.com/ai/rag/15_advanced_paradigms.html)<br>[16. 在什么场景下，你会选择使用图数据库来增强传统的向量检索？](https://xiaolinnote.com/ai/rag/16_graph_db.html)<br>[17. 如何规避RAG系统中大模型的幻觉？](https://xiaolinnote.com/ai/rag/17_hallucination.html)<br>[18. 怎么量化你的RAG效果？](https://xiaolinnote.com/ai/rag/18_evaluation.html)<br>[19. RAG知识库如何实现动态与持续更新？](https://xiaolinnote.com/ai/rag/19_dynamic_update.html)<br>[20. 在实际落地中，你觉得RAG最难的地方是哪里？](https://xiaolinnote.com/ai/rag/20_hardest_parts.html)<br>[21. 不同来源的文档发生知识冲突时，RAG应该信谁？](https://xiaolinnote.com/ai/rag/21_knowledge_conflict.html) |
| 小林面试笔记 - LLM工具调用面试题     | ✅   | [1. 什么是Function Calling？原理是什么？](https://xiaolinnote.com/ai/tools/1_function_calling.html)<br>[2. LLM是如何学会调用外部工具的？](https://xiaolinnote.com/ai/tools/2_llm_tool_learning.html)<br>[3. 大模型的Function Call能力是怎么训练出来的？](https://xiaolinnote.com/ai/tools/3_fc_training.html)<br>[4. 什么是MCP（模型上下文协议）？讲讲它的核心内容？](https://xiaolinnote.com/ai/tools/4_what_is_mcp.html)<br>[5. MCP由哪几部分组成？](https://xiaolinnote.com/ai/tools/5_mcp_components.html)<br>[6. MCP和Function Calling有什么区别？有没有实际跑过MCP？](https://xiaolinnote.com/ai/tools/6_mcp_vs_fc.html)<br>[7. Function Calling也属于工具调用，请问什么场景下使用Function Calling，什么场景下使用MCP？](https://xiaolinnote.com/ai/tools/7_fc_vs_mcp_usage.html)<br>[8. 为什么有些特定的推理模型不支持MCP协议？](https://xiaolinnote.com/ai/tools/8_reasoning_no_mcp.html)<br>[9. Skill是什么？](https://xiaolinnote.com/ai/tools/9_skill.html)<br>[10. MCP和Agent Skill的区别是什么？](https://xiaolinnote.com/ai/tools/10_mcp_vs_skill.html)<br>[11. Function Calling、Skill、MCP这三个有什么区别？](https://xiaolinnote.com/ai/tools/11_fc_skill_mcp.html)<br>[12. 什么是A2A协议？它和MCP协议的区别是什么？](https://xiaolinnote.com/ai/tools/12_a2a_protocol.html)<br>[13. MCP协议通常采用什么通信方式？](https://xiaolinnote.com/ai/tools/13_mcp_transport.html)<br>[14. 说说WebSocket和SSE通信的区别及局限性？](https://xiaolinnote.com/ai/tools/14_sse_vs_websocket.html)<br>[15. 为什么要用WebRTC协议？它和WebSocket在AI对话流中的核心差异是什么？](https://xiaolinnote.com/ai/tools/15_webrtc_vs_ws.html)<br>[16. 有没有用过大模型的网关框架？网关层解决了什么问题？](https://xiaolinnote.com/ai/tools/16_llm_gateway.html)<br>[17. 工具很多时，Agent如何做Tool Routing，减少Token并避免选错工具？](https://xiaolinnote.com/ai/tools/17_tool_routing.html)<br>[18. 工具调用格式非法、参数错误、超时或失败时，Agent如何容错？](https://xiaolinnote.com/ai/tools/18_tool_reliability.html)                                                                                                                                                                   |
| 小林面试笔记 - LangChain框架面试题 | ✅   | [1. 你了解过哪些AI Agent开发框架？](https://xiaolinnote.com/ai/langchain/agent_frameworks.html)<br>[2. 请你谈谈对LangChain中核心概念Chain的理解，以及它的核心作用与设计理念](https://xiaolinnote.com/ai/langchain/chain.html)<br>[3. LangChain的底层架构与实现原理是什么？](https://xiaolinnote.com/ai/langchain/langchain_architecture.html)<br>[4. 使用LangChain构建Agent的核心步骤是什么？](https://xiaolinnote.com/ai/langchain/build_agent.html)<br>[5. 在LangChain中，如何为Agent注册工具？](https://xiaolinnote.com/ai/langchain/tool_registration.html)<br>[6. LangChain如何实现短期记忆和长期记忆？](https://xiaolinnote.com/ai/langchain/memory.html)<br>[7. LangChain和LlamaIndex有什么区别？](https://xiaolinnote.com/ai/langchain/langchain_vs_llamaindex.html)<br>[8. 请你谈谈LangChain4j这类Java生态的LangChain衍生框架，主要帮开发者解决了哪些核心问题？它的核心适用场景是什么？](https://xiaolinnote.com/ai/langchain/langchain4j.html)<br>[9. 请你详细说说LangChain和LangGraph的核心区别是什么？](https://xiaolinnote.com/ai/langchain/langchain_vs_langgraph.html)<br>[10. LangGraph相比于LangChain有哪些核心优势？更适配哪些Agent场景？](https://xiaolinnote.com/ai/langchain/langgraph_advantages.html)<br>[11. LangChain大版本升级有哪些核心变化？](https://xiaolinnote.com/ai/langchain/version_evolution.html)<br>[12. Deep Research的实现逻辑和适用场景是什么？](https://xiaolinnote.com/ai/langchain/deep_research.html)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

Java并发：
- [美团 - Java线程池实现原理及其在美团业务中的实践](https://tech.meituan.com/2020/04/02/java-pooling-pratice-in-meituan.html)

数据库：
- [Bilibili: LSM树: NoSQL背后的秘密](https://www.bilibili.com/video/BV1d1o9YcEip)
- [稀土掘金: 面试官：你真的认为ElasticSearch比MySQL快？](https://juejin.cn/post/7384047803738325027)
- 小林Coding

消息队列：
- [腾讯云 - 《面试八股文》之Kafka 21卷](https://cloud.tencent.com/developer/article/1853417)

分布式：
- [JsonRPC协议详解（协议介绍、请求示例、响应示例）](https://developer.aliyun.com/article/1387292)
- JavaGuide
	1. 分布式 - 分布式ID - 分布式ID生成方案总结

Agent：
- [Agentic - Bilibili: MCP与Function Calling到底什么关系](https://www.bilibili.com/video/BV15YJTzkENC)
- [Agentic - BIlibili: OpenSpec新版本SDD落地实践分享（20261.X版）](https://www.bilibili.com/video/BV1KafcB4Ecn/)
- [Agentic - 知乎: 一张图拆解OpenClaw的Agent核心设计](https://zhuanlan.zhihu.com/p/2004505448938767308)
- [Agentic - 博客: Claude Code v2.1.88 深度技术剖析](https://plain-sun-1ffe.hunshcn429.workers.dev/)
- [Agentic - Github: Claude_Code上下文压缩算法深度分析.md](https://github.com/win4r/cc-notebook/blob/main/Claude_Code%E4%B8%8A%E4%B8%8B%E6%96%87%E5%8E%8B%E7%BC%A9%E7%AE%97%E6%B3%95%E6%B7%B1%E5%BA%A6%E5%88%86%E6%9E%90.md)
- [Agentic - Github: cc-notebook](https://github.com/win4r/cc-notebook)
- [Agentic - 博客: 我们为何不再使用LangChain构建AI智能体](https://octoclaw.ai/blog/why-we-no-longer-use-langchain-for-building-our-ai-agents)
- [Agentic - 知乎: 用LangChain还LangGraph？](https://zhuanlan.zhihu.com/p/28852751523)
- [Agentic - Claude: 程序化工具调用 (PTC)](https://platform.claude.com/cookbook/tool-use-programmatic-tool-calling-ptc)
- [Agentic - 知乎: 面试问Vibe Coding？这才是满分回答](https://zhuanlan.zhihu.com/p/1995647432780959913)
- [Agentic - Bilibili: 安心养虾！从OpenClaw看云上AI安全落地路径](https://www.bilibili.com/video/BV1keXqBuEMD)

TODO：
- Agentic - Claude Code民间复现教程项目`learn-claude-code`
	- 官方Github仓库：[Github: `shareAI-lab/learn-claude-code`](https://github.com/shareAI-lab/learn-claude-code)
	- 官方文档教程：[learn-claude-code](https://learn.shareai.run/zh/)
	- 民间视频教程：[Bilibili: @畅想EidolaAI 降虾十八招](https://space.bilibili.com/3546981949507978/lists/7754236)
- Agentic - OpenClaw民间复现教程项目`claw0`
	- 官方Github仓库：[Github: `shareAI-lab/claw0`](https://github.com/shareAI-lab/claw0)
- Agentic - Agent民间教程项目
	- 官方Github仓库：[Github: `cookjohn/teammcp`](https://github.com/cookjohn/teammcp)
- Agentic - 联网搜索Skill`web-access`
	- 官方Github仓库：[Github: `eze-is/web-access`](https://github.com/eze-is/web-access)
- [大话面试（需解锁付费内容）](https://open8gu.com/message-queue/kafka)
	- 消息队列 - Kafka - Kafka如何做到消息的有序性