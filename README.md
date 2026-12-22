# Parallel & GPU Computing Lab

## Experiment 2: Multithreaded Programming Using Pthreads and OpenMP

[![Course](https://img.shields.io/badge/Course-Parallel%20%26%20GPU%20Computing-blue.svg)](#)
[![Workload](https://img.shields.io/badge/Workload-10%5E9%20Iterations-orange.svg)](#)
[![Libraries](https://img.shields.io/badge/Libraries-POSIX%20Threads%20%7C%20OpenMP-green.svg)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)

This experiment focuses on the implementation and performance analysis of multithreaded programming using **POSIX Threads (Pthreads) and OpenMP**. It evaluates thread creation, work distribution, synchronization, race conditions and numerical scalability using a workload of **1,000,000,000 (10⁹) iterations**.

---

## Table of Contents

1. Executive Summary
2. Repository Structure
3. Experiment Objectives
4. Theoretical and Architectural Comparison
5. Workload Specification
6. Source Code References
7. Empirical Results and Screenshots
8. Performance Comparison and Visualizations
9. Technical Analysis and Discussion
10. Conclusion and Engineering Takeaways

---

## 1. Executive Summary

This experiment compares three approaches to numerical computation:

- Sequential CPU execution
- POSIX Threads (Pthreads)
- OpenMP

The workload consists of 1 billion numerical iterations.

The target numerical sum is:

**499999999500.00**

### Key Performance Results

| Implementation | Execution Time | Speedup |
|---|---:|---:|
| Sequential CPU | 1.418 s | 1.00× |
| Pthreads (16 Threads) | 0.136414 s | 10.395× |
| OpenMP (16 Threads) | 0.136195 s | 10.412× |

Both Pthreads and OpenMP achieve approximately 10.4× speedup using 16 threads.

### Key Finding

Both multithreading approaches demonstrate near-linear speedup up to 6 threads, achieving approximately 5.9× speedup. At 16 threads, the speedup reaches approximately 10.4×.

OpenMP delivers comparable performance to Pthreads while reducing manual thread-management complexity.

---

## 2. Repository Structure

```text
Experiment_2/
│
├── README.md
│
├── src/
│   ├── pthreads/
│   │   ├── thread1.c
│   │   ├── thread2.c
│   │   ├── thread_sum.c
│   │   ├── race.c
│   │   ├── mutex.c
│   │   └── pthread_perf.c
│   │
│   ├── openmp/
│   │   ├── omp1.c
│   │   ├── omp_sum.c
│   │   ├── omp_race.c
│   │   ├── omp_critical.c
│   │   ├── omp_barrier.c
│   │   └── omp_perf.c
│   │
│   └── sequential/
│       └── sequential.c
│
├── images/
│   ├── performance_comparison_charts.png
│   ├── execution_time_vs_threads.png
│   ├── speedup_vs_threads.png
│   ├── efficiency_vs_threads.png
│   └── terminal screenshots
│
└── scripts/
    └── generate_charts.py
```

---

## 3. Experiment Objectives

The main objectives are:

1. **Thread Lifecycle Management:** Understand thread creation, parameter passing and synchronization using `pthread_create()` and `pthread_join()`.

2. **Work Partitioning:** Divide computational workloads into smaller chunks and distribute them across multiple worker threads.

3. **Concurrency Hazards:** Understand and demonstrate race conditions caused by simultaneous access to shared variables.

4. **Synchronization:** Implement mutual exclusion using `pthread_mutex_t` and OpenMP critical sections.

5. **Thread Coordination:** Understand synchronization between threads using barriers.

6. **Performance Analysis:** Measure execution time, speedup and parallel efficiency using different thread counts.

---

## 4. Theoretical and Architectural Comparison

### 4.1 Sequential Execution

Sequential execution uses a single CPU execution path to process all iterations.

**Characteristics:**
- Single-threaded execution.
- No parallel processing.
- Used as the baseline for performance comparison.
- Executes instructions sequentially.

### 4.2 POSIX Threads (Pthreads)

Pthreads is a low-level C programming library used to create and manage multiple threads.

**Characteristics:**
- Manual thread creation.
- Explicit thread management.
- Manual workload distribution.
- Synchronization using mutex locks.
- Thread joining using `pthread_join()`.

Important functions:

- `pthread_create()`
- `pthread_join()`
- `pthread_mutex_lock()`
- `pthread_mutex_unlock()`

### 4.3 OpenMP

OpenMP is an API used for shared-memory parallel programming through compiler directives.

**Characteristics:**
- Compiler-managed thread creation.
- Parallel execution using directives.
- Automatic workload distribution.
- Reduction operations.
- Synchronization using critical sections and barriers.

Important directives:

- `#pragma omp parallel`
- `#pragma omp parallel for`
- `#pragma omp critical`
- `#pragma omp barrier`
- `reduction(+:sum)`

### Pthreads vs OpenMP

| Feature | Pthreads | OpenMP |
|---|---|---|
| Programming Model | Low-level API | Compiler directives |
| Thread Creation | Manual | Automatic |
| Thread Joining | Manual | Automatic synchronization |
| Work Distribution | Manual | Compiler/runtime managed |
| Synchronization | Mutex | Critical section |
| Reduction | Manual | Built-in reduction |
| Complexity | Higher | Lower |

---

## 5. Workload Specification

The experiment performs numerical summation over one billion iterations.

| Parameter | Value |
|---|---|
| Problem Size | 1,000,000,000 |
| Iterations | 10⁹ |
| Computation | Numerical Summation |
| Sequential Baseline | 1 Thread |
| Pthreads | 1, 2, 4, 6, 16 Threads |
| OpenMP | 1, 2, 4, 6, 16 Threads |
| Hardware Platform | Multi-core processor |
| Operating Environment | WSL2 Ubuntu |
| Logical Threads | 32 |

### Mathematical Formula

The workload calculates:

\[
S = \sum_{i=0}^{10^9-1}(i \times 10^{-6})
\]

Expected result:

```text
499999999500.00
```

---

## 6. Source Code References

### Pthreads Programs

| Program | File | Description |
|---|---|---|
| Single Thread Creation | `thread1.c` | Creates and joins a single thread |
| Multiple Thread Creation | `thread2.c` | Creates multiple worker threads |
| Work Distribution | `thread_sum.c` | Divides work into chunks |
| Race Condition | `race.c` | Demonstrates unsynchronized access |
| Mutex Synchronization | `mutex.c` | Resolves race conditions using mutex |
| Performance Benchmark | `pthread_perf.c` | Measures multithreaded performance |

### OpenMP Programs

| Program | File | Description |
|---|---|---|
| Parallel Region | `omp1.c` | Demonstrates parallel thread execution |
| Sum Reduction | `omp_sum.c` | Performs parallel numerical summation |
| Race Condition | `omp_race.c` | Demonstrates data races |
| Critical Section | `omp_critical.c` | Synchronizes shared variable access |
| Barrier Synchronization | `omp_barrier.c` | Coordinates execution between threads |
| Performance Benchmark | `omp_perf.c` | Measures OpenMP performance |

### Sequential Program

| Program | File | Description |
|---|---|---|
| Sequential Baseline | `sequential.c` | Performs single-threaded computation |

---

## 7. Empirical Results and Screenshots

The experiment includes terminal screenshots demonstrating the execution of Pthreads and OpenMP programs.

### 7.1 Environment Setup

Verification of the GCC compiler and WSL2 Ubuntu environment.

### 7.2 Pthreads Implementation

The Pthreads implementation demonstrates:

- Single-thread creation.
- Multiple-thread creation.
- Work distribution.
- Race condition demonstration.
- Mutex synchronization.

### 7.3 OpenMP Implementation

The OpenMP implementation demonstrates:

- Parallel regions.
- Thread identification.
- Work-sharing loops.
- Reduction operations.
- Race conditions.
- Critical sections.
- Barrier synchronization.

### 7.4 Scalability Benchmarks

The performance programs evaluate execution using 1, 2, 4, 6 and 16 threads.

The recorded execution times demonstrate the reduction in runtime as the number of threads increases.

---

## 8. Performance Comparison and Visualizations

### 8.1 Measured Execution Time

| Thread Count | Pthreads Time | OpenMP Time |
|---|---:|---:|
| 1 | 1.405171 s | 1.393317 s |
| 2 | 0.718377 s | 0.717785 s |
| 4 | 0.358913 s | 0.359875 s |
| 6 | 0.240157 s | 0.240754 s |
| 16 | 0.136414 s | 0.136195 s |

Sequential baseline: **1.418018 seconds**

### 8.2 Speedup Comparison

| Thread Count | Pthreads Speedup | OpenMP Speedup |
|---|---:|---:|
| 1 | 1.009× | 1.018× |
| 2 | 1.974× | 1.976× |
| 4 | 3.951× | 3.940× |
| 6 | 5.905× | 5.890× |
| 16 | 10.395× | 10.412× |

### 8.3 Parallel Efficiency

| Thread Count | Pthreads Efficiency | OpenMP Efficiency |
|---|---:|---:|
| 1 | 100.91% | 101.77% |
| 2 | 98.70% | 98.78% |
| 4 | 98.77% | 98.51% |
| 6 | 98.41% | 98.16% |
| 16 | 64.97% | 65.07% |

### 8.4 Performance Visualizations

The experiment uses charts to compare execution time, speedup and parallel efficiency.

The following charts are included:

1. Performance Comparison Chart
2. Execution Time vs Threads
3. Speedup vs Threads
4. Efficiency vs Threads

Charts are generated using Python and Matplotlib.

---

## 9. Technical Analysis and Discussion

### 9.1 Near-Linear Scaling

Between 1 and 6 threads, both Pthreads and OpenMP achieve nearly linear speedup.

At 6 threads, both implementations achieve approximately 5.9× speedup with more than 98% parallel efficiency.

### 9.2 Pthreads and OpenMP Performance

The measured execution times of Pthreads and OpenMP are very similar.

At 16 threads:

- Pthreads: 0.136414 seconds.
- OpenMP: 0.136195 seconds.

This demonstrates comparable runtime performance between the two programming models for the tested workload.

### 9.3 Performance at 16 Threads

At 16 threads, speedup reaches approximately 10.4× instead of the theoretical 16×.

The reduction in parallel efficiency can be associated with:

- Simultaneous multithreading.
- Memory bandwidth limitations.
- Thread creation overhead.
- Synchronization overhead.
- Amdahl's Law.

### 9.4 Synchronization

Synchronization is important when multiple threads access shared data.

Pthreads uses mutex locks, while OpenMP provides critical sections and barriers to coordinate parallel execution.

---

## 10. Conclusion and Engineering Takeaways

This experiment demonstrates the implementation and performance analysis of multithreaded programming using Pthreads and OpenMP.

The experiment covers thread creation, work distribution, synchronization, race conditions and scalability.

The results show:

1. Both Pthreads and OpenMP improve performance compared with sequential execution.
2. Near-linear scaling is observed up to 6 threads.
3. Both approaches achieve approximately 10.4× speedup at 16 threads.
4. OpenMP provides a simpler programming model with comparable measured performance.
5. Synchronization mechanisms are essential for maintaining correctness in multithreaded applications.

The experiment highlights the importance of parallel programming techniques in improving computational performance.

---

## Technologies Used

- C Programming
- POSIX Threads (Pthreads)
- OpenMP
- GCC Compiler
- Linux / WSL2 Ubuntu
- Python
- Matplotlib
- Git and GitHub

---

**Course:** Parallel and GPU Computing Lab

**Experiment Number:** 2

**Experiment Title:** Multithreaded Programming Using Pthreads and OpenMP

**Workload:** 1,000,000,000 Numerical Iterations
