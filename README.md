# Synchronized Concurrency-Controlled Election Simulator

## 📌 Overview
This project is a multi-threaded and multi-process voting system built in C. It serves as a practical demonstration of fundamental Operating System concepts, specifically solving the classic **Readers-Writers problem** using POSIX semaphores and shared memory. 

## ✨ Key Features
* **Readers-Writers Synchronization:** Implements "readers preference" using POSIX named semaphores to ensure data integrity without starving result viewers.
* **Multi-Model Concurrency:** Dynamically switches between `pthreads` (for local voters) and `fork()` child processes (for remote voters).
* **Shared Memory IPC:** Utilizes `mmap` to maintain a single source of truth across entirely separate process address spaces.
* **Named Pipe Admin Channel:** Allows remote administration via terminal commands using a FIFO (`/tmp/voting_admin_fifo`).
* **Worker Thread Pool:** Optimizes batch processing by using a fixed pool of threads and condition variables.
* **Atomic Duplicate Prevention:** Secures the voting logic against race conditions.
* **Graphical UI:** Built with SFML 2.6 for real-time visual monitoring.

## 🛠️ Prerequisites
To compile and run this project, you need a Linux environment with GCC and the CSFML development libraries installed.

**Ubuntu/Debian installation:**
```bash
sudo apt update
sudo apt install build-essential libcsfml-dev
