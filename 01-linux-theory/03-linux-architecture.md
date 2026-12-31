
# 3. Linux Architecture

## 1. Introduction

Linux architecture refers to the internal structure of the Linux operating system. It explains how users, applications, the shell, kernel, and hardware interact with each other.

Linux follows a layered architecture in which the kernel acts as the core component and manages communication between software and hardware.

## 2. Linux Architecture Diagram

![Linux Architecture](../images/linux-architecture.png)

### Basic Layers of Linux Architecture

Linux architecture consists of the following major layers:

1. User Space
2. System Call Interface
3. Kernel Space
4. Hardware

## 3. Components of Linux Architecture

### 1. User Space

User Space is the area where users and applications execute their programs.

It contains:

**A. Shell**

- Shell acts as an interface between the user and the operating system.
- It accepts commands from the user and interprets them.
- It passes requests to the kernel through system calls.

Examples:
- Bash
- Zsh
- Ksh
- Fish

**B. Applications**

Applications are programs that perform specific tasks for users.

Examples:
- Web browsers
- Text editors
- Media players
- Database applications

### 2. System Call Interface

A System Call is a mechanism through which user-space applications request services from the kernel.

In simple words, system calls act as a bridge between user space and kernel space.

Examples of system calls:

| System Call | Purpose |
|---|---|
| open() | Opens a file |
| read() | Reads data |
| write() | Writes data |
| close() | Closes a file |
| fork() | Creates a new process |
| execve() | Executes a program |

Example:

When a user opens a file, the application requests the kernel to access the file using system calls.

### 3. Kernel Space

Kernel Space is the privileged area where the Linux kernel executes.

The kernel is the core component of Linux. It manages system resources and controls communication between software and hardware.

#### Major Functions of the Kernel

**A. Process Management**

- Creates and manages processes.
- Allocates CPU time to processes.
- Handles process scheduling.

**B. Memory Management**

- Allocates and deallocates memory.
- Manages RAM usage.
- Provides virtual memory management.

**C. File System Management**

- Manages files and directories.
- Controls file access.
- Supports different file systems.

**D. Device Management**

- Manages hardware devices.
- Uses device drivers to communicate with hardware.
- Handles input and output operations.

**E. Network Management**

- Manages network communication.
- Handles network protocols.
- Controls data transmission and reception.

### 4. Hardware

Hardware refers to the physical components of a computer system.

The Linux kernel communicates with hardware and manages its resources.

Examples:

| Hardware | Function |
|---|---|
| CPU | Executes instructions |
| RAM | Temporarily stores running programs and data |
| HDD/SSD | Stores files and operating system data |
| Network Interface Card | Provides network connectivity |
| Keyboard | Accepts user input |

## 4. Linux Architecture Working Diagram

The following diagram shows how the different layers communicate.

```mermaid
flowchart TB
    A["USER SPACE"]
    B["Shell"]
    C["Applications"]
    D["SYSTEM CALL INTERFACE"]
    E["KERNEL SPACE"]
    F["Process Management"]
    G["Memory Management"]
    H["File System"]
    I["Device Drivers"]
    J["Network Management"]
    K["HARDWARE"]
    L["CPU | RAM | HDD/SSD | Network Devices"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L
```

## 5. How Does Linux Architecture Work?

Let's understand with a real-world example.

Suppose a user wants to open a file using a Linux application.

1. The user gives a command or clicks an application.
2. The shell or application processes the request.
3. The application makes a system call to request file access.
4. The kernel receives the request.
5. The kernel checks file permissions and communicates with the storage device through the appropriate drivers.
6. The requested file data is returned to the application.

This is how Linux allows applications to interact with hardware securely.

## 6. User Space vs Kernel Space

| User Space | Kernel Space |
|---|---|
| Runs user applications | Runs the Linux kernel |
| Has restricted privileges | Has privileged access |
| Contains shells and applications | Contains kernel components |
| Cannot directly access hardware | Manages hardware access |
| Application failures are generally isolated | Kernel failures can affect the entire system |

## 7. Important Points to Remember

- Linux follows a layered architecture.
- User Space contains shells and applications.
- System calls provide an interface between user space and kernel space.
- Kernel is the core component of Linux.
- Kernel manages CPU, memory, processes, files and devices.
- Hardware includes CPU, RAM, storage and other physical devices.
- The kernel operates with privileged access.


Process management, memory management, file system management, device management and network management.
