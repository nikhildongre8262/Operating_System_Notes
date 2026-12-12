
# Virtual Memory

## 1. What is Virtual Memory?

Virtual memory provides each process with its own virtual address space.

The OS and hardware memory-management unit (MMU) translate virtual addresses into physical addresses.

Not all virtual memory pages need to be present in RAM simultaneously.

## 2. Demand Paging

Demand paging loads a page into physical memory when it is needed.

## 3. Page Fault

A page fault occurs when a process accesses a virtual memory page that is not currently present in physical memory.

The OS handles the fault and determines whether the access is valid and how to make the page available.

## 4. Page Replacement Algorithms

### FIFO
First In First Out.

Replaces the page that entered memory first.

### LRU
Least Recently Used.

Replaces the page that has not been used for the longest time.

### Optimal
Replaces the page that will not be needed for the longest time in the future.

Used mainly as a theoretical benchmark.

## 5. Thrashing

Thrashing occurs when excessive paging causes the system to spend too much time handling page faults instead of executing useful work.

## 6. Virtual Memory Benefits

- Process isolation
- Efficient memory utilization
- Large virtual address spaces
- Simplified memory allocation
- Support for demand paging

## 7. Virtual Memory vs Physical Memory

| Virtual Memory | Physical Memory |
|---|---|
| Address space presented to processes | Actual RAM |
| Managed by OS and MMU | Installed memory hardware |
| Uses virtual addresses | Uses physical addresses |

## 8. Interview Questions

1. What is virtual memory?
2. What is demand paging?
3. What is a page fault?
4. Explain FIFO and LRU.
5. What is thrashing?
6. Difference between virtual and physical memory?
7. What is a page table?

## Key Takeaway

Virtual memory provides process isolation and flexible memory management by mapping virtual addresses to physical memory.
