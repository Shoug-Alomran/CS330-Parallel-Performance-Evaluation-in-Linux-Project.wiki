# CS330 – Parallel Performance Evaluation in Linux

Welcome to the **CS330 Parallel Performance Evaluation Project** wiki.

This project consists of two main phases:

* **Phase 1:** Linux environment setup and C program execution
* **Phase 2:** Java multithreaded performance evaluation

The project evaluates both environment configuration and parallel performance behavior.

---

# Project Overview

The objective of this project is to:

* Configure a Linux virtual machine environment
* Compile and execute programs in Linux
* Implement multithreaded computation in Java
* Measure execution time under different thread counts
* Analyze scalability and performance limits

---

# Phase 1 – Linux Environment & C Program Execution

## Objective

Phase 1 focuses on setting up a Linux environment and compiling/executing a C program.

## Tasks Completed

* Installed VirtualBox
* Created Ubuntu virtual machine
* Installed build tools (`build-essential`)
* Compiled provided C program using `gcc`
* Executed the program successfully
* Documented system specifications

## Tools Used

* VirtualBox
* Ubuntu Linux
* GCC Compiler
* Linux Terminal

## Output

* Successful compilation and execution screenshots
* Documented machine specifications

Phase 1 ensures a stable Linux environment before proceeding to performance evaluation.

---

# Phase 2 – Parallel Java Performance Evaluation

## Objective

Phase 2 evaluates the performance of a Java program that computes the **sum of cubes** of an integer array using multiple threads.

Thread counts tested:

* 1 (baseline)
* 2
* 4
* 6
* 8

---

## Program Description

The program:

1. Generates an array of integers (values < 100)
2. Divides the array evenly among threads
3. Each thread computes the cube of assigned elements
4. Partial sums are combined
5. The result is validated against single-thread execution
6. Execution time is measured

---

# Performance Metrics

The following were calculated:

* Execution Time (milliseconds)
* Speedup
  `Speedup = T(1) / T(n)`
* Percentage Improvement
* Thread count where performance begins decreasing

All official benchmarks were executed on a **single machine** to ensure consistency.

---

# Experimental Setup

* Operating System: Linux (Ubuntu)
* Language: Java
* Timing Method: `System.nanoTime()`
* Multiple runs per thread configuration (averaged)
* Same machine used for all measurements

Machine specifications are documented in the final report.

---

# Observations

* Performance improves when increasing threads initially.
* Speedup is not linear due to overhead.
* Beyond a certain number of threads, performance decreases.
* Overhead sources include:

  * Thread management
  * Synchronization
  * Context switching
  * CPU resource contention

---

# Team Members

* Shoug Alomran
* Layan Bin Dayel
* Aryam Yahya Almansour
* Danah Altuwaijri
* Rana Alfaris

---

This wiki documents the full implementation, methodology, and performance evaluation for both phases of the CS330 project.