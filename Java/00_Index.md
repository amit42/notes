# Java Ecosystem — Advanced Topics

## What this book covers

This is **not** a Java fundamentals book. It assumes you know the language. It covers two operational/advanced topics that matter in production Java systems:

### Part I — Java Concurrency (chapters 1–3)

The classic Java threading model: threads, locks, semaphores, monitors, volatile, the memory model, and the patterns that come up in senior-engineering interviews and production code alike.

### Part II — Kubernetes Operations (chapter 4)

The practical Kubernetes operational topics specifically: pod autoscaling, cluster autoscaling, monitoring, alerting, instrumentation, disaster recovery, logging, centralized log aggregation.

## Reading paths

### "I'm preparing for a senior Java interview"

Read all of Part I. Critical material: chapters 1.2, 1.3 (deadlocks, monitors), 2.2 (memory model, volatile), 3.1 (producer-consumer).

### "I need to operate Java microservices on K8s"

Read chapter 4. Good complement to the Backend tome's K8s chapter.

### "I'm responsible for both"

Read in order. The chapters are independent but the book has a coherent arc.

---

## Chapter 1 — Concurrency Fundamentals

- [1.1 Threads, Processes, Concurrency](./01_Concurrency_Fundamentals/01-threads-processes-concurrency.md)
- [1.2 Synchronization, Mutexes, Semaphores](./01_Concurrency_Fundamentals/02-synchronization-and-locks.md)
- [1.3 Deadlocks, Races, Monitors](./01_Concurrency_Fundamentals/03-deadlocks-races-monitors.md)

## Chapter 2 — Java's Threading Model

- [2.1 Java Threading Primitives](./02_Java_Threading/01-java-threading-primitives.md)
- [2.2 Memory Model and Volatile](./02_Java_Threading/02-memory-model-and-volatile.md)
- [2.3 wait/notify and Condition Variables](./02_Java_Threading/03-wait-notify-and-conditions.md)

## Chapter 3 — Concurrency Patterns in Java

- [3.1 Producer-Consumer / Blocking Queue](./03_Concurrency_Patterns/01-producer-consumer.md)
- [3.2 Thread Pools and Executors](./03_Concurrency_Patterns/02-thread-pools-and-executors.md)
- [3.3 Common Interview Problems](./03_Concurrency_Patterns/03-common-interview-problems.md)
- [3.4 Named Interview Problems: Walked-Through Case Studies](./03_Concurrency_Patterns/04-named-interview-problems.md)

## Chapter 4 — Kubernetes Operations

- [4.1 Pod Autoscaling (HPA)](./04_Kubernetes_Operations/01-pod-autoscaling.md)
- [4.2 Cluster Autoscaling](./04_Kubernetes_Operations/02-cluster-autoscaling.md)
- [4.3 Monitoring and Alerting](./04_Kubernetes_Operations/03-monitoring-and-alerting.md)
- [4.4 Debugging and Disaster Recovery](./04_Kubernetes_Operations/04-debugging-and-disaster-recovery.md)

---

## Cheat-sheet — Java Concurrency

- **Process** ≠ **Thread**: process has its own memory; threads share it within a process.
- **Concurrency** ≠ **Parallelism**: structured-to-run independently vs actually running simultaneously.
- **synchronized**: easiest mutual exclusion. Per-object monitor lock.
- **volatile**: makes writes visible to other threads but doesn't guarantee atomicity.
- **ReentrantLock**: more flexible than synchronized (tryLock, interruptible, fair, conditions).
- **Semaphore**: counting access; useful for limiting concurrent operations.
- **wait/notify**: low-level signaling; must be called under monitor lock.
- **Java's monitor**: Mesa-style (signaled thread waits to reacquire lock).
- **Memory Model**: defines happens-before; reordering by JIT and CPU is possible without sync.
- **Reentrant Lock + Condition**: modern equivalent of synchronized + wait/notify.
- **BlockingQueue**: the workhorse for producer-consumer.
- **ExecutorService**: thread pool abstraction; use this instead of raw threads.

## Cheat-sheet — Kubernetes Operations

- **Horizontal Pod Autoscaler (HPA)**: scales pod count on metrics (CPU, custom).
- **Vertical Pod Autoscaler (VPA)**: adjusts pod's CPU/memory requests. Rare in production.
- **Cluster Autoscaler**: adjusts node count. Coordinated with HPA.
- **Metrics Server**: pulls metrics from kubelets; required for HPA basic mode.
- **Prometheus + Alertmanager**: the standard alerting stack.
- **Four golden signals**: latency, traffic, errors, saturation. Alert on these.
- **Alerting**: page on user-impacting issues; ticket on internal-only issues.
- **Logging**: structured (JSON), centralized (Loki, ELK, Datadog).
- **Instrumentation**: traces (Jaeger / Tempo), metrics (Prometheus), logs (Loki).
- **Disaster recovery**: backups + GitOps + practiced restore.
- **Multi-cloud**: same patterns work on GKE, EKS, AKS — cluster autoscaler implementation varies.

---

