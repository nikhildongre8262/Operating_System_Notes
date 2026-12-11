
# Operating System Architecture

## 1. What is OS Architecture?

OS architecture describes how operating system components are organized and communicate.

## 2. Monolithic Kernel

Most OS services run inside kernel space.

Advantages:
- High performance
- Direct communication between components

Disadvantages:
- Large kernel
- A faulty component can affect the entire system

Example: Linux uses a monolithic kernel with modular capabilities.

## 3. Microkernel

Only essential services run in kernel space. Other services operate in user space.

Advantages:
- Better isolation
- Modular design

Disadvantages:
- Communication overhead

Examples: MINIX 3 and QNX.

## 4. Hybrid Kernel

Combines ideas from monolithic and microkernel architectures.

Example: Windows NT architecture and Apple's XNU kernel.

## 5. System Architecture Layers

1. User Applications
2. System Libraries
3. System Call Interface
4. Kernel
5. Hardware

## Key Difference

| Monolithic | Microkernel | Hybrid |
|---|---|---|
| Most services in kernel | Minimal kernel services | Combines approaches |
| High performance | Strong isolation | Balanced design |
| Large kernel | Small kernel | Mixed architecture |
