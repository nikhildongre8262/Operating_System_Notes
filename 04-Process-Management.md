
# Process Management

## 1. What is a Process?

A process is a program currently being executed.

Example:
Opening Chrome creates one or more processes.

## 2. Process States

- New: Process is being created.
- Ready: Waiting for CPU.
- Running: Currently executing.
- Waiting: Waiting for an event or I/O.
- Terminated: Execution has finished.

## 3. Process Control Block (PCB)

PCB stores information about a process.

It contains:
- Process ID (PID)
- Process State
- CPU Registers
- Program Counter
- Scheduling Information
- Memory Information
- I/O Status

## 4. Process vs Program

| Program | Process |
|---|---|
| Passive file | Running instance |
| Stored on disk | Uses system resources |
| Static | Dynamic |
| No PID by itself | Has a PID |

## 5. Context Switching

Context switching occurs when the CPU switches from one process or thread to another.

Steps:
1. Save current execution state.
2. Select another task.
3. Restore its execution state.
4. Resume execution.

## 6. Process Creation

A process may create another process.

The creating process is called the parent process, and the new process is called the child process.

## 7. Important Terms

- PID: Process Identifier
- PCB: Process Control Block
- Context Switching: Switching CPU execution
- Zombie Process: A terminated process whose exit status has not yet been collected by its parent (Unix-like systems).
- Orphan Process: A process whose parent has terminated.

## Practical Linux Commands

ps aux
top
htop
pidof firefox
kill PID
```

# 5. Thread Management

**File:** `05-Thread-Management.md`

<CodeBlock language="markdown" editable>
# Thread Management

## 1. What is a Thread?

A thread is the smallest unit of CPU execution within a process.

## 2. Types of Threads

- User-Level Threads
- Kernel-Level Threads

## 3. Process vs Thread

| Process | Thread |
|---|---|
| Independent execution unit | Execution unit inside process |
| Separate address space | Shares process address space |
| More overhead | Usually less overhead |
| Communication can be expensive | Communication is easier |

## 4. Multithreading

Multithreading allows multiple threads within a process to execute concurrently.

Example:
A browser can use different threads for UI, networking, and background work.

## 5. Benefits

- Improved responsiveness
- Resource sharing
- Better concurrency
- Efficient task execution

## 6. Thread Problems

- Race Condition
- Deadlock
- Thread Starvation
- Synchronization Issues
