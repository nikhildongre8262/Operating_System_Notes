
# Memory Management

## 1. What is Memory Management?

Memory management is an operating system function responsible for allocating, tracking, and releasing memory used by processes.

## 2. Types of Memory

### RAM
Temporary memory used by running applications.

### ROM
Non-volatile memory used to store firmware.

### Cache Memory
High-speed memory that stores frequently accessed data.

### Registers
Small and very fast storage locations inside the CPU.

## 3. Memory Allocation

Memory allocation assigns memory space to processes.

Types:

- Contiguous Allocation
- Non-Contiguous Allocation

## 4. Fragmentation

### Internal Fragmentation
Wasted space inside an allocated memory block.

### External Fragmentation
Free memory exists in scattered blocks, making large contiguous allocations difficult.

## 5. Paging

Paging divides:

- Virtual memory into pages.
- Physical memory into frames.

Pages are mapped to physical frames using page tables.

## 6. Segmentation

Segmentation divides memory into variable-sized logical sections.

Examples:
- Code Segment
- Data Segment
- Stack Segment
- Heap Segment

## 7. Paging vs Segmentation

| Paging | Segmentation |
|---|---|
| Fixed-size blocks | Variable-size blocks |
| Pages and frames | Logical segments |
| Can cause internal fragmentation | Can cause external fragmentation |

## 8. Memory Protection

The OS prevents processes from accessing memory that they are not authorized to access.

## 9. Interview Questions

1. What is memory management?
2. What is RAM?
3. What is cache memory?
4. What is fragmentation?
5. Difference between internal and external fragmentation?
6. What is paging?
7. What is segmentation?
8. Difference between paging and segmentation?

## Key Takeaway

Memory management helps the OS use RAM efficiently while protecting processes from unauthorized memory access.
