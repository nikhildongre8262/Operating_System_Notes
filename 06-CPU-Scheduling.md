
# CPU Scheduling

## 1. What is CPU Scheduling?

CPU scheduling is the process of selecting a process from the ready queue and allocating CPU time to it.

## 2. Objectives of CPU Scheduling

- Maximize CPU utilization.
- Increase throughput.
- Minimize waiting time.
- Minimize turnaround time.
- Improve response time.

## 3. Important Scheduling Algorithms

### FCFS (First Come First Serve)
- Processes execute in arrival order.
- Non-preemptive scheduling.
- Simple to implement.

### SJF (Shortest Job First)
- Process with the shortest CPU burst executes first.
- Can be preemptive or non-preemptive.

### SRTF (Shortest Remaining Time First)
- Preemptive version of SJF.
- Process with the shortest remaining CPU time gets priority.

### Round Robin (RR)
- Each process receives a fixed time quantum.
- Commonly used in time-sharing systems.

### Priority Scheduling
- CPU is allocated based on priority.
- Can be preemptive or non-preemptive.
- Starvation can occur.

## 4. Preemptive vs Non-Preemptive

| Preemptive | Non-Preemptive |
|---|---|
| CPU can interrupt a process | Process keeps CPU until it blocks or finishes |
| Better responsiveness | Simpler scheduling |
| More context switching | Usually fewer interruptions |

## 5. Important Formulas

Turnaround Time = Completion Time - Arrival Time

Waiting Time = Turnaround Time - CPU Burst Time

Response Time = First CPU Start Time - Arrival Time

## 6. Practical Example: Round Robin

Time Quantum = 2 ms

| Process | Burst Time |
|---|---:|
| P1 | 5 ms |
| P2 | 3 ms |

Execution order:

P1 → P2 → P1 → P2 → P1

## 7. Important Terms

- Ready Queue
- CPU Burst
- Time Quantum
- Throughput
- Waiting Time
- Turnaround Time
- Response Time
- Context Switching

## 8. Interview Questions

1. What is CPU scheduling?
2. Explain FCFS.
3. What is Round Robin scheduling?
4. Difference between SJF and SRTF?
5. What is starvation?
6. What is aging in CPU scheduling?
7. What is context switching?

## Key Takeaway

CPU scheduling helps the operating system distribute CPU time efficiently among processes.
