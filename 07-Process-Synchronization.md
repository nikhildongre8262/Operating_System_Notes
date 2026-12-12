
# Process Synchronization

## 1. What is Process Synchronization?

Process synchronization coordinates multiple processes or threads when they access shared resources.

Its purpose is to prevent data inconsistency and race conditions.

## 2. Race Condition

A race condition occurs when multiple threads access shared data and the final result depends on the timing of their execution.

Example:

Two threads access the same bank balance.

Initial Balance = 1000

Thread A adds 500.
Thread B subtracts 200.

Without proper synchronization, the final balance may be incorrect.

## 3. Critical Section

A critical section is a part of a program where shared resources are accessed.

A good critical-section solution should provide:

- Mutual Exclusion
- Progress
- Bounded Waiting

## 4. Mutex

A mutex is a locking mechanism that allows only one thread at a time to access a protected resource.

Example:
A thread locks a shared file before updating it.

## 5. Semaphore

A semaphore is a synchronization mechanism that uses a counter to control access to resources.

Types:

### Binary Semaphore
- Value is generally 0 or 1.
- Used for signaling and mutual exclusion.

### Counting Semaphore
- Can hold multiple values.
- Controls access to a limited number of resources.

## 6. Mutex vs Semaphore

| Mutex | Semaphore |
|---|---|
| Locking mechanism | Signaling/counter mechanism |
| Usually has ownership | Does not necessarily have ownership |
| Typically protects one critical section | Can manage multiple resource instances |

## 7. Other Synchronization Mechanisms

- Monitors
- Atomic Operations
- Spinlocks
- Condition Variables

## 8. Practical Example

Suppose multiple users try to book the same seat.

Without synchronization:
Two users might reserve the same seat.

With synchronization:
Only one operation can update the seat availability at a time.

## 9. Interview Questions

1. What is process synchronization?
2. What is a race condition?
3. What is a critical section?
4. What is a mutex?
5. What is a semaphore?
6. Difference between mutex and semaphore?
7. What is mutual exclusion?

## Key Takeaway

Synchronization protects shared resources and ensures consistent execution in concurrent programs.
