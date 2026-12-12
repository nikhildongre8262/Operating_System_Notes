
# Deadlocks

## 1. What is Deadlock?

A deadlock occurs when two or more processes wait indefinitely for resources held by one another.

As a result, none of the processes can continue.

## 2. Four Necessary Conditions of Deadlock

All four conditions must hold simultaneously for a deadlock to occur.

### 1. Mutual Exclusion
A resource can be used by only one process at a time.

### 2. Hold and Wait
A process holds one resource while waiting for another.

### 3. No Preemption
Resources cannot be forcibly taken away from a process.

### 4. Circular Wait
Processes form a circular chain where each process waits for a resource held by the next process.

## 3. Practical Example

Process P1:
- Holds Resource R1.
- Waits for Resource R2.

Process P2:
- Holds Resource R2.
- Waits for Resource R1.

Both processes wait indefinitely.

## 4. Deadlock Handling Methods

### Deadlock Prevention
Ensure at least one necessary deadlock condition cannot occur.

### Deadlock Avoidance
Allocate resources only when the system remains in a safe state.

### Deadlock Detection
Identify whether deadlock has occurred.

### Deadlock Recovery
Recover by terminating processes or preempting resources where possible.

## 5. Banker's Algorithm

Banker's Algorithm is a deadlock avoidance algorithm.

It checks whether granting a resource request keeps the system in a safe state.

## 6. Deadlock vs Starvation

| Deadlock | Starvation |
|---|---|
| Processes wait indefinitely due to circular resource dependencies | A process waits indefinitely because resources are repeatedly allocated to others |
| Other processes involved may stop progressing | Other processes can continue |
| Handled through deadlock strategies | Can be reduced using fair scheduling |

## 7. Interview Questions

1. What is deadlock?
2. Explain four deadlock conditions.
3. What is Banker's Algorithm?
4. Difference between deadlock and starvation?
5. What is a safe state?
6. How can deadlocks be prevented?
7. What is circular wait?

## Key Takeaway

Deadlock management ensures processes do not remain permanently blocked while waiting for resources.
