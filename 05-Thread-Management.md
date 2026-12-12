
# Thread Management

## 1. What is a Thread?

A thread is the smallest unit of CPU execution within a process.

A process can contain multiple threads that execute different tasks concurrently.

Example:
A web browser may use separate threads for:
- User interface
- Network operations
- Background tasks
- Page rendering

## 2. Types of Threads

### User-Level Threads
- Managed by a user-level thread library.
- Kernel may not be aware of individual threads.
- Faster to manage in some implementations.

### Kernel-Level Threads
- Managed directly by the operating system.
- Kernel schedules individual threads.
- Supports true parallel execution when multiple CPU cores are available.

## 3. Process vs Thread

| Process | Thread |
|---|---|
| Independent execution unit | Execution unit within a process |
| Has separate address space | Shares process memory |
| Higher creation overhead | Generally lower creation overhead |
| Communication uses IPC mechanisms | Threads can communicate through shared memory |

## 4. Multithreading

Multithreading allows multiple threads within a process to execute concurrently.

Benefits:
- Improved application responsiveness
- Better CPU utilization
- Resource sharing
- Efficient task execution

## 5. Thread States

Common conceptual thread states:
- New
- Ready
- Running
- Blocked/Waiting
- Terminated

## 6. Thread Synchronization Problems

- Race Condition
- Deadlock
- Starvation
- Data Inconsistency

## 7. Practical Example

A download manager can use:
- Thread 1: Download file.
- Thread 2: Update progress bar.
- Thread 3: Check download status.

## 8. Interview Questions

1. What is a thread?
2. Difference between process and thread?
3. What is multithreading?
4. What is a race condition?
5. What is thread synchronization?
6. What are user-level and kernel-level threads?

## Key Takeaway

Threads allow a process to perform multiple tasks concurrently while sharing its resources.
