
# System Calls

## 1. What are System Calls?

System calls provide an interface through which user applications request services from the operating system kernel.

## 2. Why are System Calls Required?

Applications generally run in user mode and cannot directly perform privileged kernel operations.

System calls provide a controlled way to request those operations.

## 3. Types of System Calls

### Process Control
- Create processes
- Terminate processes
- Execute programs
- Wait for processes

### File Management
- Open files
- Read files
- Write files
- Close files

### Device Management
- Request device operations
- Access device information

### Information Maintenance
- Get system information
- Get process information
- Set system attributes

### Communication
- Send and receive data
- Create communication channels

### Protection
- Manage access permissions
- Control resource access

## 4. Examples of Linux System Calls

fork()
execve()
wait()
open()
read()
write()
close()
getpid()

## 5. Practical Example

When an application reads a file:

1. Application requests file access.
2. A system call transfers the request to the kernel.
3. Kernel checks permissions.
4. Kernel performs the requested operation.
5. Result is returned to the application.

## 6. System Call vs Function Call

| System Call | Function Call |
|---|---|
| Requests OS kernel service | Calls a program function |
| May involve privilege transition | Usually remains in the same execution context |
| Example: read() system call | Example: strlen() library function |

Note: A library function can internally invoke system calls.

## 7. Interview Questions

1. What is a system call?
2. Why are system calls needed?
3. What is the difference between user mode and kernel mode?
4. Explain fork().
5. What does execve() do?
6. Difference between system call and function call?

## Key Takeaway

System calls provide a controlled interface between applications and the operating system kernel.
