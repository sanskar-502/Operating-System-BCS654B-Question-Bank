# Fundamentals of Operating Systems (BCS654B)
## University Exam Q&A — All 5 Modules (Complete Edition)

> All questions from: Dec 2025/Jan 2026 paper · June/July 2025 paper · Model Question Paper — deduplicated, organized by module.

---

# MODULE 1 — Introduction to Operating Systems

---

### Q1. Define Operating System. Explain how a modern computer system works with a suitable block diagram.

**Definition:**
An Operating System (OS) is system software that manages computer hardware resources and provides a platform for application programs. It acts as an **intermediary** between the user and hardware. Two roles:
- **Resource Allocator** — allocates CPU, memory, I/O devices fairly and efficiently.
- **Control Program** — controls execution of programs to prevent errors and misuse.

**Four Components of a Computer System:**

| Component | Role |
|---|---|
| Hardware | CPU, memory, I/O devices |
| Operating System | Controls and coordinates hardware among applications |
| Application Programs | Compilers, browsers, word processors — solve user problems |
| Users | People or machines using the system |

**Block Diagram:**
```
┌─────────────────────────────────────────┐
│             USERS                        │
├──────────────┬──────────────────────────┤
│  Compiler    │  Browser  │  Database     │
├──────────────┴──────────────────────────┤
│            OPERATING SYSTEM              │
├──────────────┬──────────────────────────┤
│     CPU      │  Memory   │  I/O Devices  │
│                HARDWARE                  │
└─────────────────────────────────────────┘
                  (BUS)
```

**How a Modern Computer Works:**
1. Power on → **bootstrap program** (in ROM/EEPROM/firmware) loaded. Initializes hardware, loads OS kernel, starts first process (`init`).
2. OS is **interrupt-driven** — events signaled by hardware/software interrupts. CPU stops current work → looks up **interrupt vector** for ISR address → executes ISR → resumes.
3. CPUs and device controllers share a **common bus** to shared memory and run concurrently.
4. **DMA (Direct Memory Access)** handles bulk I/O: device controller transfers entire blocks directly to/from memory without CPU intervention — only 1 interrupt per block instead of 1 per byte.

---

### Q2. Discuss various services provided by the Operating System.

**Services for Users:**

| Service | Description |
|---|---|
| **User Interface** | CLI (command line), GUI (graphical), or batch interface for user interaction |
| **Program Execution** | Load program into memory, run it, handle normal or abnormal termination |
| **I/O Operations** | Programs cannot directly control I/O devices — OS provides safe, controlled access |
| **File-System Manipulation** | Create, read, write, delete files and directories; manage permissions |
| **Communications** | Exchange information between processes on same or different machines (shared memory or message passing) |
| **Error Detection** | Detect and correct errors in CPU, memory, I/O devices, user programs; take appropriate action |

**Services for Efficient System Operation:**

| Service | Description |
|---|---|
| **Resource Allocation** | Allocate CPU cycles, memory, files, I/O devices among competing processes fairly |
| **Accounting** | Track which users use how much of which resources; useful for billing and statistics |
| **Protection & Security** | Ensure concurrent processes don't interfere; authenticate users; defend against external attacks |

---

### Q3. Explain multiprogramming, multiprocessing, and multitasking.

**Multiprogramming:**
OS keeps **multiple jobs in memory simultaneously**. When the running process waits for I/O, OS switches to another job — CPU is never idle. Maximizes CPU utilization.

**Multitasking (Time-Sharing):**
A logical extension of multiprogramming. CPU switches among jobs so **rapidly** (e.g., every 100ms) that each user can interact with their program in real time — response time < 1 second. Every user feels they have a dedicated machine. Requires: virtual memory, CPU scheduling, disk management.

**Multiprocessing (Parallel Processing):**
System has **more than one processor**, sharing the bus, clock, memory, and peripherals.
- **Symmetric Multiprocessing (SMP):** All processors are peers — each runs a copy of the OS and can execute any task. No master-slave. (Linux, Windows, Solaris)
- **Asymmetric Multiprocessing:** Master-slave arrangement — master processor allocates tasks to slave processors.

**Benefits of Multiprocessing:**
1. **Increased Throughput** — more work done per unit time.
2. **Economy of Scale** — shared peripherals and power supply reduce cost.
3. **Increased Reliability** — failure of one processor slows but does NOT halt the system (**graceful degradation / fault tolerance**).

---

### Q4. What is a System Call? Explain different types of system calls.

**Definition:**
A system call is the **programmatic interface** between a running user program and the OS kernel. It allows user programs to request OS services. Typically written in C/C++ and accessed via an API (Win32, POSIX, Java API).

**How it works:** User program calls an API function (e.g., `read()`) → triggers a software **trap** → CPU switches from user mode to kernel mode (mode bit = 0) → OS executes the service → returns result → mode bit = 1 (user mode).

**Parameter Passing Methods:** (1) Registers, (2) Memory block (address passed in register), (3) Stack.

**Five Categories:**

| Category | Examples | Purpose |
|---|---|---|
| **1. Process Control** | fork(), exit(), wait(), exec(), abort() | Create/terminate processes, wait, load programs |
| **2. File Management** | open(), close(), read(), write(), create(), delete() | File operations |
| **3. Device Management** | request(), release(), read(), write(), ioctl() | Manage hardware devices |
| **4. Information Maintenance** | getpid(), time(), alarm(), sleep() | Get/set system information |
| **5. Communications** | pipe(), shmget(), send(), receive(), connect() | IPC — message passing or shared memory |

---

### Q5. Explain different types of computer system architecture.

**1. Single Processor Systems:**
One main general-purpose CPU. May have special-purpose processors (disk controller, keyboard processor) with limited instruction sets — these do NOT run user processes.

**2. Multiprocessor Systems (Parallel/Tightly-Coupled):**
Two or more processors sharing bus, clock, memory, and peripherals.
- **SMP:** All processors are peers; each runs its own OS copy; any processor can do any job. Most common today.
- **Asymmetric:** Master-slave — master schedules and controls slaves.
- **Advantages:** Increased throughput, economy of scale, fault tolerance (graceful degradation).
- **Blade Servers:** Multiple processor/I/O boards in one chassis; each can boot independently.

**3. Clustered Systems:**
Multiple separate systems coupled via **LAN**, sharing storage. Provides **high availability**.
- **Asymmetric Clustering:** One machine on hot standby; monitors active machines; takes over on failure.
- **Symmetric Clustering:** Two or more hosts run applications AND monitor each other simultaneously — more efficient.
- **Parallel Clusters:** Multiple hosts access same data; need **DLM (Distributed Lock Manager)** to prevent conflicts.

---

### Q6. Define Operating System and explain the dual mode of operation.

**Definition:** *(See Q1)*

**Dual-Mode Operation:**
Hardware provides (at least) two modes to protect the OS from errant user programs:

| Mode | Mode Bit | Who runs here |
|---|---|---|
| **Kernel Mode** (Monitor Mode) | **0** | OS only — all instructions including privileged |
| **User Mode** | **1** | User programs — only non-privileged instructions |

**Mode Transitions:**
- System boots in **kernel mode**
- OS loads → runs user programs in **user mode** (bit = 1)
- On interrupt/trap/system call → hardware switches to **kernel mode** (bit = 0)
- After OS service → returns to **user mode** (bit = 1)

**Privileged Instructions** (kernel mode only):
- I/O control instructions
- Timer management
- Interrupt enable/disable
- Switch to user mode

If a user program attempts a privileged instruction → hardware traps to OS → program terminated (protection violation).

**Timer:**
Prevents any process from monopolizing the CPU (infinite loop). Timer set before scheduling; if process exceeds its time, OS regains control.

---

### Q7. With a neat diagram, explain computer system organization and operation.

**Computer System Organization:**
A general-purpose computer has one or more CPUs and a set of device controllers connected through a **common bus** that provides access to shared memory.

```
┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
│ CPU  │   │ Disk │   │ USB  │   │ GPU  │
│      │   │ Ctrl │   │ Ctrl │   │      │
└──┬───┘   └──┬───┘   └──┬───┘   └──┬───┘
   │           │           │           │
   └───────────┴───────────┴───────────┘
                     BUS
                      │
               ┌──────┴──────┐
               │ Main Memory  │
               │   (RAM)      │
               └─────────────┘
```

**Key Points:**
- Each **device controller** manages a specific device type and has a local buffer.
- CPU moves data between main memory and local buffers.
- **Bootstrap program** (stored in ROM/firmware): initialized at power-on; loads OS kernel; starts `init`.
- OS is **interrupt-driven**: events signaled by hardware interrupts (from devices) or software traps (exceptions, system calls).
- **Interrupt Vector:** A table of starting addresses for all Interrupt Service Routines (ISRs).
- **DMA:** For bulk transfer — device controller moves entire blocks to/from memory directly, generating only 1 interrupt per block (not 1 per byte).

---

### Q8. List and explain the user and operating system interface.

**Three Types of User-OS Interface:**

**1. Command-Line Interface (CLI) / Shell:**
- User types commands at a prompt; OS interprets and executes.
- On UNIX/Linux: called **shells** — Bourne shell, C shell, Korn shell, bash.
- Two approaches: (a) command built into shell code, (b) command is a separate executable file loaded and run (UNIX approach — adding new commands doesn't change the shell).

**2. Graphical User Interface (GUI):**
- Desktop metaphor — icons, windows, menus, mouse pointer.
- User point-and-clicks rather than typing.
- First developed at Xerox PARC; popularized by Apple, then Windows.
- Also touchscreens (smartphones, tablets).
- Advantage: very user-friendly; no need to memorize commands.

**3. Batch Interface:**
- Commands entered in a file; file submitted to OS to execute as a job.
- No user interaction during execution.
- Used for large batch processing tasks.

**Note:** Some systems have both CLI and GUI. UNIX/Linux traditionally CLI-heavy; macOS/Windows GUI-heavy but both support CLI. System administrators often prefer CLI for speed and scripting.

---

### Q9. Explain briefly process management and memory management.

**Process Management:**
A process is a program in execution — the unit of work in a modern OS.

**OS responsibilities:**
1. Creating and deleting user and system processes.
2. Suspending and resuming processes.
3. Providing mechanisms for process **synchronization**.
4. Providing mechanisms for process **communication (IPC)**.
5. Providing mechanisms for **deadlock handling**.

Processes need resources (CPU time, memory, files, I/O devices). A single-threaded process has one Program Counter; multi-threaded processes have multiple PCs.

**Memory Management:**
Main memory = large array of bytes, each with a unique address. CPU can ONLY access main memory and registers directly.

**OS responsibilities:**
1. Keep track of which parts of memory are in use and by whom.
2. Decide which processes/data to move into and out of memory (scheduling).
3. Allocate and de-allocate memory space as needed.

Memory management enables multiprogramming — multiple processes resident in memory, with hardware protection (base and limit registers) ensuring processes don't corrupt each other's memory.

---

### Q10. Explain the different views of operating systems (User View and System View).

An operating system can be viewed from two primary vantage points:

**1. The User View:**
This view depends entirely on the interface being used and the hardware:

- **Personal Computers (PCs):** Designed for **ease of use**, with secondary focus on performance and security. The goal is a seamless user experience.
- **Mainframes / Minicomputers:** A user sits at a terminal connected to a mainframe. The OS is designed to **maximize resource utilization** — ensuring CPU, memory, and I/O are shared fairly among all users.
- **Workstations connected to networks:** A compromise between individual usability and resource sharing.
- **Handhelds / Smartphones:** Designed for individual usability, utilizing touchscreens and voice interfaces.

**2. The System View:**
From the computer's perspective, the OS is the program most intimately involved with the hardware:

- **Resource Allocator:** The OS manages all hardware (CPU time, memory, file storage, I/O devices). When processes conflict, it decides how to allocate resources **fairly and efficiently**.
- **Control Program:** The OS controls the execution of user programs to prevent errors and improper use, especially regarding I/O devices.

**Summary Table:**

| View | Who Sees It | Primary Goal |
|---|---|---|
| **User View (PC)** | Individual user | Ease of use |
| **User View (Mainframe)** | Multiple terminal users | Resource utilization |
| **User View (Handheld)** | Mobile user | Usability, battery life |
| **System View (Resource Allocator)** | OS designer | Fair, efficient allocation |
| **System View (Control Program)** | OS designer | Prevent errors and misuse |

📌 **Key Point:** The OS definition changes based on who you ask. From the user's side it's about convenience; from the system's side it's about control and allocation. Both views are correct.

---

### Q11. Define Operating System. Explain the dual-mode operation of OS with a neat diagram.

**Definition:**
An Operating System (OS) is system software that acts as an intermediary between the user and the computer hardware. It functions primarily as:
- **Resource Allocator** — managing CPU, memory, and I/O devices
- **Control Program** — preventing errors and improper use of the system

**Dual-Mode Operation:**
To ensure proper operation and protect the OS from errant user programs, hardware provides two distinct modes of execution:

| Mode | Mode Bit | Description |
|---|---|---|
| **User Mode** | 1 | Executing on behalf of a user application. Privileged instructions are restricted. |
| **Kernel Mode** | 0 | Also called supervisor/monitor mode. Executing on behalf of OS. All instructions including privileged ones can be executed. |

**State Transition Diagram:**

```
       USER PROCESS EXECUTING
                │
                │ (System Call / Trap / Interrupt)
                ▼
      ┌──────────────────────────┐
      │   Mode bit = 1 → 0       │  (Hardware switches to Kernel Mode)
      └──────────────────────────┘
                │
                ▼
       EXECUTE OS KERNEL SERVICE
                │
                │ (Return from System Call)
                ▼
      ┌──────────────────────────┐
      │   Mode bit = 0 → 1       │  (Hardware switches back to User Mode)
      └──────────────────────────┘
                │
                ▼
       RESUME USER PROCESS EXECUTION
```

**When mode transitions happen:**
- System call by user program → User mode → Kernel mode
- Interrupt or trap (e.g., divide by zero, illegal instruction) → User mode → Kernel mode
- After OS finishes servicing → Kernel mode → User mode

**Why dual-mode is necessary:**
Without dual-mode, a buggy or malicious user program could execute privileged I/O instructions, modify OS data structures, or crash the entire system. The mode bit ensures only the OS (in kernel mode) can execute privileged operations.

**Privileged Instructions (kernel mode only):**
- Switch to user mode
- I/O control instructions
- Timer management
- Interrupt management

📌 **Key Point:** Mode bit = 0 → Kernel; Mode bit = 1 → User. Hardware sets mode bit automatically on interrupts/traps.

---

### Q12. Write a short note on Application Program Interface (API).

An **Application Program Interface (API)** specifies a set of functions that are available to an application programmer, including the parameters passed to each function and the return values the programmer can expect.

Rather than invoking raw system calls directly (which are complex, low-level, and vary between different operating systems), programmers write code using APIs. The API's **runtime support library** handles the actual mapping to the underlying OS system calls behind the scenes.

**Three most common APIs:**

| API | Platform |
|---|---|
| **Win32 API** | Windows systems |
| **POSIX API** | UNIX, Linux, macOS (virtually all POSIX-based systems) |
| **Java API** | Programs running on the Java Virtual Machine (JVM) |

**How API maps to System Call (example: `open()` in POSIX):**
```
User Program
    │
    │ calls open("file.txt", O_RDONLY)   ← API function
    ▼
Runtime Support Library (libc)
    │
    │ invokes system call number via table
    ▼
OS Kernel executes sys_open()            ← actual system call
    │
    ▼
Returns file descriptor to program
```

**Why use APIs instead of direct system calls?**

1. **Portability:** A program written using a standard API can compile and run on any system that supports that API. For example, POSIX code runs on both Linux and macOS without modification.
2. **Ease of Use:** System calls often require detailed hardware/register knowledge. APIs provide higher-level, easier-to-use function signatures.
3. **Abstraction:** Programmers don't need to know the system call number or how parameters are passed in registers.

📌 **Key Point:** API = programmer-friendly wrapper around system calls. POSIX API is the most important for UNIX/Linux. The runtime library (e.g., libc) sits between the API and the kernel, translating API calls to system calls using a numbered table.

---

# MODULE 2 — Process Management & Threads

---

### Q13. Define Process. Explain the layout of a process in memory. Explain process states with a transition diagram and PCB.

**Definition:**
A **process** is a **program in execution** (active entity). A program on disk is a passive entity; a process in memory is active. The current activity is indicated by the **Program Counter** and CPU registers.

**Layout of a Process in Memory (4 sections):**
```
High Address ┌───────────┐
             │  STACK    │ ← Local variables, return addresses, function parameters (grows ↓)
             ├───────────┤
             │  (free)   │ ← Stack grows down, Heap grows up
             ├───────────┤
             │  HEAP     │ ← Dynamically allocated memory: malloc(), new (grows ↑)
             ├───────────┤
             │  DATA     │ ← Global and static variables
             ├───────────┤
             │  TEXT     │ ← Compiled program code (read-only)
Low Address  └───────────┘
```

**Five Process States:**

| State | Meaning |
|---|---|
| **New** | Process is being created |
| **Ready** | Has all resources; waiting for CPU assignment |
| **Running** | Instructions executing on CPU |
| **Waiting** | Waiting for I/O completion or some event |
| **Terminated** | Process has finished |

**State Transition Diagram:**
```
        admitted                  interrupt
  NEW ──────────► READY ◄───────────────── RUNNING ──► TERMINATED
                    │      scheduler dispatch  ↑
                    └──────────────────────────┘
                                  │
                         I/O or event wait
                                  ↓
                              WAITING
                                  │
                         I/O or event completion
                                  └──────────────────────► READY
```

> Only **ONE** process can be in Running state per CPU at any time.

**Process Control Block (PCB):**
The OS maintains one PCB per process (also called Task Control Block):

| PCB Field | Description |
|---|---|
| Process State | New/Ready/Running/Waiting/Terminated |
| Process ID (PID) | Unique identifier |
| Program Counter | Address of next instruction |
| CPU Registers | All registers (accumulators, stack pointer, etc.) saved on context switch |
| CPU Scheduling Info | Priority, queue pointers |
| Memory-Management Info | Base/limit registers, page tables |
| Accounting Info | CPU time used, time limits |
| I/O Status Info | Allocated devices, list of open files |

---

### Q14. Discuss different types of CPU schedulers (Short-term, Medium-term, Long-term).

**1. Long-Term Scheduler (Job Scheduler):**
- Selects from the **job pool on disk** and loads processes into memory.
- Controls the **degree of multiprogramming** (how many processes are in memory).
- Invoked **infrequently** (seconds or minutes) — can be slow.
- Should maintain a good mix of I/O-bound and CPU-bound processes.

**2. Short-Term Scheduler (CPU Scheduler):**
- Selects from the **ready queue** which process gets the CPU next.
- Invoked very **frequently** (every few milliseconds) — must be extremely fast.
- A slow CPU scheduler is itself wasteful.

**3. Medium-Term Scheduler (Swapper):**
- **Swaps out** processes from memory to disk to reduce load/degree of multiprogramming.
- **Swaps in** processes back when memory is available and system is ready.
- Helps improve process mix; relieves memory pressure.

```
Job Pool (Disk)
      │ Long-term
      ▼
  Ready Queue ──Short-term──► CPU
      ↑                         │
      │  Medium-term            │ interrupt or I/O
      ├──(swap in)◄── Suspended ◄──────────────────
```

---

### Q15. Define Thread. How is it different from a process? Explain benefits of multithreaded programming.

**Thread Definition:**
A thread is the **basic unit of CPU utilization**. It consists of: Thread ID, Program Counter, Register set, and Stack. Threads of the same process share: code section, data section, and OS resources (open files, signals).

**Process vs Thread:**

| Process | Thread |
|---|---|
| Heavyweight | Lightweight (part of a process) |
| Has own memory space | Shares memory with other threads in same process |
| Context switch needs OS interface (more expensive) | Thread switch faster (within same address space) |
| Multiple processes → more resources | Multiple threads → fewer resources |
| One blocking doesn't affect others | One blocking can be overcome by other threads in same process |

**Benefits of Multithreaded Programming:**

1. **Responsiveness:** If one thread is blocked (e.g., waiting for I/O), other threads of the same process continue. Application stays responsive. Example: web browser can render a page while downloading in another thread.

2. **Resource Sharing:** Threads automatically share the code, data, and files of the process — no extra setup needed for communication.

3. **Economy:** Creating a thread is much cheaper than creating a process (~30× faster thread creation; ~5× faster context switch in Solaris). Web servers create a new thread (not process) per request.

4. **Scalability / Utilization of Multiprocessors:** In a multiprocessor system, different threads can run truly in parallel on different CPUs. A single-threaded process can only use one CPU — wasteful.

---

### Q16. Discuss different multithreading models with their advantages and disadvantages.

**Three Models:**

**1. Many-to-One (M:1):**
Many user-level threads → ONE kernel thread.
```
User:   [T1] [T2] [T3]
             ↓
Kernel:    [K1]
```
- **Advantage:** Thread management in user space → efficient.
- **Disadvantages:** Blocking system call blocks **entire process**. Cannot run in parallel on multiprocessors.
- **Examples:** Solaris green threads, GNU Portable Threads.

**2. One-to-One (1:1):**
Each user thread → its own kernel thread.
```
User:   [T1] [T2] [T3]
         ↓    ↓    ↓
Kernel: [K1] [K2] [K3]
```
- **Advantages:** True concurrency; if one thread blocks, others continue. True parallelism on multiprocessors.
- **Disadvantage:** Creating each user thread requires creating a kernel thread → overhead; must limit thread count.
- **Examples:** Windows NT/XP/2000, Linux.

**3. Many-to-Many (M:N):**
Many user threads → fewer (or equal) kernel threads.
```
User:   [T1][T2][T3][T4][T5]
           \   |   /
Kernel:   [K1] [K2] [K3]
```
- **Advantages:** Developers create as many user threads as needed; kernel creates enough kernel threads; true parallelism; blocking system call doesn't block entire process.
- **Examples:** HP-UX, Tru64 UNIX.

**Two-Level Model:** Extension of M:N — also allows a user thread to be **permanently bound** to a specific kernel thread.

| Model | Blocking | Parallelism | Overhead |
|---|---|---|---|
| Many-to-One | All threads block | No | Low |
| One-to-One | Only that thread | Yes | High |
| Many-to-Many | Only that thread | Yes | Moderate |

---

### Q17. Define Thread. Discuss the three main thread libraries.

**Thread Library:** Provides the API for creating and managing threads.
- **User-space library:** All code/data in user space; invoking = local function call.
- **Kernel-level library:** Supported by OS; invoking = system call.

**Three Main Libraries:**

**1. POSIX Pthreads:**
- POSIX standard API — a **specification**, not an implementation.
- Can be implemented as user or kernel level.
- Used in: **UNIX, Solaris, Linux**.
- Key functions: `pthread_create()`, `pthread_join()`, `pthread_exit()`.
```c
pthread_t tid;
pthread_attr_t attr;
pthread_attr_init(&attr);
pthread_create(&tid, &attr, runner, argv[1]);  // create thread
pthread_join(tid, NULL);                        // wait for thread
```

**2. Win32 Threads:**
- **Kernel-level library** on Windows systems.
- Implements **1:1 (One-to-One)** mapping.
- Key function: `CreateThread()`.
- Each thread has: Thread ID, Register set, Separate user/kernel stacks, Private data storage (TEB — Thread Environment Block).
- Parent waits with: `WaitForSingleObject(ThreadHandle, INFINITE)`.

**3. Java Threads:**
- Threads are the **basic model of Java program execution**.
- Two techniques: (1) Extend `Thread` class and override `run()`; (2) Implement `Runnable` interface.
- `start()` actually creates the thread and calls `run()`.
- `join()` makes parent wait for child thread to finish.
- On Windows → uses Win32 threads; on UNIX/Linux → uses Pthreads.
```java
Thread thrd = new Thread(new Summation(upper, sumObject));
thrd.start();
thrd.join();
```

---

### Q18. Explain different types of Interprocess Communication (IPC) with neat diagram.

**Why IPC:** Cooperating processes share data and need to exchange information. Two models:

**1. Shared Memory:**
A region of memory is shared between processes. Processes communicate by reading/writing the shared region. System calls only needed to establish it; after that, communication happens at **memory speed**.

**Classic Example — Producer-Consumer:**
```c
#define BUFFER_SIZE 10
item buffer[BUFFER_SIZE];
int in = 0;   // next free position (producer writes here)
int out = 0;  // first full position (consumer reads here)
// Empty: in == out
// Full: (in+1)%BUFFER_SIZE == out
```
```
Producer ──write──► [Circular Buffer] ──read──► Consumer
                     (shared memory)
```
**Advantage:** Fast; large data; no kernel involvement after setup.

**2. Message Passing:**
Processes exchange messages via `send()` and `receive()` — OS kernel provides the channel.

**Direct Communication:**
- Processes explicitly name each other: `send(P, message)`, `receive(Q, message)`.
- One link per pair; established automatically.

**Indirect Communication (Mailboxes/Ports):**
- Messages sent to named mailboxes: `send(A, message)`, `receive(A, message)`.
- Multiple processes can share a mailbox.
```
Process P ──send──► [Mailbox A] ──receive──► Process Q
```

**Synchronization:**
- **Blocking (synchronous):** Sender waits until received; receiver waits until message available.
- **Non-blocking (asynchronous):** Sender/receiver continues without waiting.

| | Shared Memory | Message Passing |
|---|---|---|
| Speed | Faster (memory speed) | Slower (kernel involved) |
| Data size | Large | Small |
| Complexity | More complex | Simpler |
| System calls | Only at setup | Every send/receive |
| Best for | Same machine | Distributed systems |

---

### Q19. Explain the following: i) Context Switching, ii) Process Creation, iii) Process Termination.

**i) Context Switching:**

Context switching is the mechanism where the CPU is switched from one process to another.

**How it works:**
When an interrupt or system call occurs:
1. OS **saves the current state** (context) of the running process into its PCB
2. OS **loads the saved context** of the next scheduled process from its PCB
3. New process begins/resumes execution

**Context includes:** CPU registers, Program Counter (PC), memory management information (page tables, base/limit registers).

**Key facts:**
- Context switch time is **pure overhead** — system does no useful work while switching
- Hardware support (multiple register sets) can speed it up
- Speed depends on memory speed and number of registers

```
Process P₀          OS               Process P₁
──────────       ──────────          ──────────
executing ──→  save state (PCB₀)
                  ↓
               reload state (PCB₁) ──→ executing
               ←── save state (PCB₁)
               reload state (PCB₀)
executing ←──
```

**ii) Process Creation:**

A process (parent) may create several new processes (children) during execution, forming a **tree of processes**.

**Mechanism (UNIX/Linux):**
- `fork()` system call creates a new child process — an exact duplicate of the parent's address space
- Both parent and child continue execution at the instruction after `fork()`
- `fork()` returns **0 to child**, **child's PID to parent**, **-1 on error**
- Child usually calls `exec()` to replace its memory space with a new program
- Parent may call `wait()` to block until child completes

**Resource sharing options:**
1. Parent and child share **all** resources
2. Child shares a **subset** of parent's resources
3. Parent and child share **no** resources

**Process tree (Solaris example):**
`sched (pid=0)` → `init (pid=1)` → all user processes

**iii) Process Termination:**

A process terminates when it finishes executing its last statement and calls `exit()`.

**What happens on termination:**
- OS **deallocates all resources** — memory, open files, I/O buffers
- Output data passed from child to parent via `wait()`

**Parent terminating a child (`abort()`):**
- Child has exceeded its allocated resources
- Task assigned to child is no longer required
- Parent is exiting → OS terminates all children (**cascading termination**)

**Cascading Termination:** When a parent terminates, all its children (and descendants) are also terminated by the OS.

📌 **Key Points:** fork()=create; exec()=load new program; wait()=parent waits; exit()=terminate + free resources; cascading = parent dies → all children die.

---

# MODULE 3 — CPU Scheduling & Process Synchronization

---

### Q20. List CPU scheduling criteria. Explain with an example.

**Five Scheduling Criteria:**

| Criterion | Goal | Optimize |
|---|---|---|
| **CPU Utilization** | Keep CPU as busy as possible (40%–90% in practice) | Maximize |
| **Throughput** | Number of processes completed per time unit | Maximize |
| **Turnaround Time** | Total time from submission to completion = waiting + execution + I/O | Minimize |
| **Waiting Time** | Total time spent waiting in the ready queue only | Minimize |
| **Response Time** | Time from submission until first response is produced (not output complete) | Minimize |

**Key Formulas:**
- TAT = Completion Time − Arrival Time
- WT = TAT − Burst Time
- Average WT = Σ(WT) / n

**Example (FCFS, all arrive at t=0):**

| Process | BT | Order | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 24 | 1st | 24 | 24 | 0 |
| P2 | 3 | 2nd | 27 | 27 | 24 |
| P3 | 3 | 3rd | 30 | 30 | 27 |

**Avg WT = (0+24+27)/3 = 17 ms** — convoy effect: P2 and P3 wait behind P1.
If order P2,P3,P1: Avg WT = (6+0+3)/3 = **3 ms** — much better.

---

### Q21. Apply FCFS scheduling algorithm for the given data and calculate Average Waiting Time and Average Turnaround Time.

*(Data: P1 AT=2 BT=2, P2 AT=5 BT=6, P3 AT=0 BT=4, P4 AT=0 BT=7, P5 AT=7 BT=4)*

**Step 1: Sort by Arrival Time:** P3(0,4), P4(0,7), P1(2,2), P2(5,6), P5(7,4)

**Gantt Chart:**
```
| P3 | P4 | P1  | P2      | P5    |
0    4   11   13        19       23
```

| Process | AT | BT | CT | TAT = CT−AT | WT = TAT−BT |
|---|---|---|---|---|---|
| P3 | 0 | 4 | 4 | 4 | 0 |
| P4 | 0 | 7 | 11 | 11 | 4 |
| P1 | 2 | 2 | 13 | 11 | 9 |
| P2 | 5 | 6 | 19 | 14 | 8 |
| P5 | 7 | 4 | 23 | 16 | 12 |

**Average Waiting Time = (0+4+9+8+12)/5 = 33/5 = 6.6 ms**
**Average Turnaround Time = (4+11+11+14+16)/5 = 56/5 = 11.2 ms**

---

### Q22. Calculate Average Waiting Time and Average Turnaround Time using Preemptive SJF (SRTF) and FCFS.

*(Data: P1 AT=0 BT=9, P2 AT=1 BT=4, P3 AT=2 BT=9, P4 AT=3 BT=5)*

**FCFS (arrival order):**
```
| P1(0-9) | P2(9-13) | P3(13-22) | P4(22-27) |
```
| P | AT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 0 | 9 | 9 | 0 |
| P2 | 1 | 13 | 12 | 8 |
| P3 | 2 | 22 | 20 | 11 |
| P4 | 3 | 27 | 24 | 19 |

**Avg WT = (0+8+11+19)/4 = 38/4 = 9.5 ms; Avg TAT = (9+12+20+24)/4 = 16.25 ms**

**Preemptive SJF (SRTF):**
- t=0: P1(9) starts.
- t=1: P2(4) arrives. P1 remaining=8 > 4 → preempt P1, run P2.
- t=2: P3(9) arrives. P2 remaining=3 < 9 → continue P2.
- t=3: P4(5) arrives. P2 remaining=2 < 5 → continue P2.
- t=5: P2 done. Ready: P1(8), P3(9), P4(5). Shortest=P4 → run P4.
- t=10: P4 done. Ready: P1(8), P3(9). Shortest=P1 → run P1.
- t=18: P1 done. Only P3 left → run P3.
- t=27: P3 done.

**Gantt Chart:**
```
| P1(0-1) | P2(1-5) | P4(5-10) | P1(10-18) | P3(18-27) |
```

| P | AT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 0 | 18 | 18 | 18-9=9 |
| P2 | 1 | 5 | 4 | 4-4=0 |
| P3 | 2 | 27 | 25 | 25-9=16 |
| P4 | 3 | 10 | 7 | 7-5=2 |

**Avg WT = (9+0+16+2)/4 = 27/4 = 6.75 ms; Avg TAT = (18+4+25+7)/4 = 13.5 ms**

---

### Q23. Calculate Average Waiting Time and Average Turnaround Time using FCFS and Round Robin (q=3ms).

*(Data: P1 AT=0 BT=4, P2 AT=1 BT=5, P3 AT=3 BT=9, P4 AT=5 BT=3)*

**FCFS:**
```
| P1(0-4) | P2(4-9) | P3(9-18) | P4(18-21) |
```
| P | AT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 0 | 4 | 4 | 0 |
| P2 | 1 | 9 | 8 | 3 |
| P3 | 3 | 18 | 15 | 6 |
| P4 | 5 | 21 | 16 | 13 |

**Avg WT = (0+3+6+13)/4 = 5.5 ms; Avg TAT = (4+8+15+16)/4 = 10.75 ms**

**Round Robin (q=3ms):**
Process arrival order with q=3:

```
t=0: P1 runs (needs 4ms, runs 3ms) → P1 remaining=1
t=3: P2 arrives (needs 5ms), P3 not yet. Queue: [P2, P1]
t=3: P2 runs → P2 remaining=2
t=6: Queue: [P1, P3, P4]. P1 runs → P1 finishes (1ms) at t=7.
t=7: Queue: [P3, P4, P2]. P3 runs 3ms → P3 remaining=6
t=10: P4 runs 3ms → P4 done at t=13.
t=13: P2 runs 2ms → P2 done at t=15.
t=15: P3 runs 3ms → P3 remaining=3.
t=18: P3 runs 3ms → P3 done at t=21.
```

**Gantt (approx):**
```
|P1(0-3)|P2(3-6)|P1(6-7)|P3(7-10)|P4(10-13)|P2(13-15)|P3(15-18)|P3(18-21)|
```

| P | AT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 0 | 7 | 7 | 3 |
| P2 | 1 | 15 | 14 | 9 |
| P3 | 3 | 21 | 18 | 9 |
| P4 | 5 | 13 | 8 | 5 |

**Avg WT = (3+9+9+5)/4 = 6.5 ms; Avg TAT = (7+14+18+8)/4 = 11.75 ms**

---

### Q24. Calculate Average Waiting Time and Average Turnaround Time using SRTF and Priority Scheduling.

*(Data: P1 AT=0 BT=9 PR=2, P2 AT=1 BT=5 PR=1, P3 AT=3 BT=6 PR=4, P4 AT=5 BT=3 PR=3)*
*(Lower priority number = higher priority)*

**SRTF (Preemptive SJF):**
- t=0: P1(9) runs.
- t=1: P2(5) arrives. P1 remaining=8 > 5 → preempt, run P2.
- t=3: P3(6) arrives. P2 remaining=3 < 6 → continue P2.
- t=5: P4(3) arrives. P2 remaining=1 < 3 → continue P2.
- t=6: P2 done. Ready: P1(8), P3(6), P4(3). P4(3) shortest → run P4.
- t=9: P4 done. Ready: P1(8), P3(6). P3(6) shortest → run P3.
- t=15: P3 done. Run P1.
- t=23: P1 done.

```
| P1(0-1) | P2(1-6) | P4(6-9) | P3(9-15) | P1(15-23) |
```
| P | AT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 0 | 23 | 23 | 14 |
| P2 | 1 | 6 | 5 | 0 |
| P3 | 3 | 15 | 12 | 6 |
| P4 | 5 | 9 | 4 | 1 |

**Avg WT = (14+0+6+1)/4 = 5.25 ms**

**Priority Scheduling (lower number = higher priority, non-preemptive for simplicity):**
At t=0, only P1 → runs. At t=1, P2(PR=1, highest) arrives but P1 is running (non-preemptive).
After P1 finishes at t=9: Ready = P2(PR=1), P3(PR=4), P4(PR=3). Highest = P2 → runs.

```
| P1(0-9) | P2(9-14) | P4(14-17) | P3(17-23) |
```
| P | AT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 0 | 9 | 9 | 0 |
| P2 | 1 | 14 | 13 | 8 |
| P3 | 3 | 23 | 20 | 14 |
| P4 | 5 | 17 | 12 | 9 |

**Avg WT = (0+8+14+9)/4 = 7.75 ms**

---

### Q25. Calculate Average Waiting Time for Round Robin (quantum=4ms).

*(Data: P1 BT=24, P2 BT=3, P3 BT=3, all arrive at t=0, q=4ms)*

**Gantt Chart (q=4):**
```
| P1(0-4) | P2(4-7) | P3(7-10) | P1(10-14) | P1(14-18) | P1(18-22) | P1(22-26) |
```
*(P2 finishes in 1 quantum = 3ms; P3 finishes in 1 quantum = 3ms; P1 needs 24ms = 6 quanta)*

| Process | BT | CT | TAT | WT |
|---|---|---|---|---|
| P1 | 24 | 26 | 26 | 2 |
| P2 | 3 | 7 | 7 | 4 |
| P3 | 3 | 10 | 10 | 7 |

**Average Waiting Time = (2+4+7)/3 = 4.33 ms**
**Average Turnaround Time = (26+7+10)/3 = 14.33 ms**

---

### Q26. Define Critical Section Problem. Explain with diagram. Write and explain Peterson's solution.

**Critical Section Problem:**
When multiple processes share data, each has a **critical section** — code where shared data is accessed. The problem: if two processes enter their critical sections simultaneously → data inconsistency.

**Structure:**
```c
do {
    // ENTRY SECTION
    // ─── Critical Section ───
    // EXIT SECTION
    // Remainder Section
} while(true);
```

**Three Requirements for a valid solution:**
1. **Mutual Exclusion:** Only ONE process in critical section at a time.
2. **Progress:** If no process is in CS, any wishing to enter can do so — decision not postponed indefinitely.
3. **Bounded Waiting:** A limit on how many times other processes enter CS after a process has requested entry (no starvation).

**Peterson's Solution (for 2 processes P0, P1 — where j = 1-i):**

Shared variables:
```c
int turn;          // whose turn to enter CS
boolean flag[2];   // flag[i]=true means Pi wants to enter CS
```

Code for process Pi:
```c
do {
    flag[i] = true;               // signal: Pi wants to enter
    turn = j;                     // give other process a chance
    while (flag[j] && turn == j); // wait if Pj wants AND it's Pj's turn
    // ─── CRITICAL SECTION ───
    flag[i] = false;              // signal: Pi is done
    // Remainder Section
} while(true);
```

**Why it satisfies all 3 requirements:**
- **Mutual Exclusion:** Pi enters only if `flag[j]==false` OR `turn==i`. Both processes cannot satisfy the condition simultaneously since `turn` is a single variable (either i or j).
- **Progress:** If Pj doesn't want to enter (`flag[j]==false`), Pi enters immediately without waiting.
- **Bounded Waiting:** Pi will wait at most ONE entry by Pj before getting its turn.

---

### Q27. Define Semaphore. Discuss the usage and implementation of Semaphores.

**Definition:**
A semaphore S is an **integer variable** accessed only through two standard atomic operations:

```c
wait(S) {             // also called P() — to test
    while (S <= 0)
        ;             // busy wait
    S--;
}

signal(S) {           // also called V() — to increment
    S++;
}
```

**All modifications to S in wait() and signal() are ATOMIC** — no other process can modify S simultaneously.

**Types:**

**1. Binary Semaphore (Mutex Lock):** Value = 0 or 1. Used for mutual exclusion.
```c
semaphore mutex = 1;
do {
    wait(mutex);      // enter CS
    // Critical Section
    signal(mutex);    // exit CS
} while(true);
```

**2. Counting Semaphore:** Value = unrestricted non-negative integer. Used to control access to a resource with multiple instances.
- Initialize to the number of available resources.
- `wait()` decrements (use resource); `signal()` increments (release resource).
- When count = 0 → all resources in use → process blocks.

**Implementation Without Busy Waiting (Blocking):**
Instead of spinning in a loop, the process blocks itself (put on a waiting queue):
```c
typedef struct {
    int value;
    struct process *list;  // waiting queue
} semaphore;

wait(semaphore *S) {
    S->value--;
    if (S->value < 0) {
        add process to S->list;
        block();           // suspend process
    }
}

signal(semaphore *S) {
    S->value++;
    if (S->value <= 0) {
        remove process P from S->list;
        wakeup(P);         // resume suspended process
    }
}
```

**Disadvantages of semaphores:**
- Easy to misuse (e.g., calling wait twice or forgetting signal → deadlock)
- Hard to detect timing errors

---

### Q28. Explain how semaphores can be used to solve the Dining Philosophers problem.

**Problem:**
Five philosophers sit at a round table, alternating between thinking and eating. Five chopsticks are placed between them (one between each pair). A philosopher needs **both chopsticks** (left and right) to eat. Must not take a chopstick already in use.

**Semaphore Representation:**
```c
semaphore chopstick[5];  // all initialized to 1
```

**Philosopher i's code:**
```c
do {
    wait(chopstick[i]);            // pick up left chopstick
    wait(chopstick[(i+1) % 5]);    // pick up right chopstick
    // ─── EAT ───
    signal(chopstick[i]);           // put down left chopstick
    signal(chopstick[(i+1) % 5]);  // put down right chopstick
    // ─── THINK ───
} while(true);
```

**Problem — Deadlock Risk:**
If all 5 philosophers simultaneously pick up their left chopstick → each holds 1 and waits for the right → circular wait → **deadlock**.

**Solutions to prevent deadlock:**
1. Allow at most **4 philosophers** at the table simultaneously.
2. Philosopher picks up **both chopsticks atomically** (only if both are free).
3. **Asymmetric solution:** Odd-numbered philosophers pick left then right; even-numbered pick right then left. This breaks circular wait.

---

### Q29. Explain the Readers-Writers problem and its solution using semaphores.

**Problem:**
A shared database is accessed by:
- **Readers:** Can read simultaneously — no conflict if only reading.
- **Writers:** Need exclusive access — no other reader or writer allowed.

**First Readers-Writers Problem (readers have priority — no reader waits unless writer has permission):**

```c
semaphore rw_mutex = 1;  // mutual exclusion for writers
semaphore mutex = 1;     // protect read_count
int read_count = 0;      // number of active readers
```

**Writer:**
```c
do {
    wait(rw_mutex);       // exclusive access
    // ─── WRITING ───
    signal(rw_mutex);
} while(true);
```

**Reader:**
```c
do {
    wait(mutex);
    read_count++;
    if (read_count == 1) wait(rw_mutex);  // 1st reader blocks writers
    signal(mutex);
    // ─── READING ───
    wait(mutex);
    read_count--;
    if (read_count == 0) signal(rw_mutex); // last reader releases writer
    signal(mutex);
} while(true);
```

**Explanation:**
- First reader locks `rw_mutex` — blocks writers.
- Subsequent readers just increment `read_count` — all read together.
- Last reader releases `rw_mutex` — allows a waiting writer in.
- Writers get exclusive access; readers share access.

---

### Q30. Explain the Producer-Consumer problem and its solution using semaphores.

**Problem:**
Producer produces items into a shared bounded buffer; consumer removes items. Constraints:
- Producer must wait when buffer is **full**.
- Consumer must wait when buffer is **empty**.
- No concurrent access to the buffer by both at the same time.

**Three Semaphores:**
```c
semaphore mutex = 1;   // mutual exclusion for buffer
semaphore empty = N;   // number of empty slots (initially N)
semaphore full = 0;    // number of full slots (initially 0)
```

**Producer:**
```c
do {
    produce item;
    wait(empty);         // wait if no empty slots
    wait(mutex);         // enter critical section
    add item to buffer;
    signal(mutex);       // exit critical section
    signal(full);        // one more item available
} while(true);
```

**Consumer:**
```c
do {
    wait(full);          // wait if no items to consume
    wait(mutex);         // enter critical section
    remove item from buffer;
    signal(mutex);       // exit critical section
    signal(empty);       // one more empty slot
    consume item;
} while(true);
```

---

### Q31. Write a short note on Contention Scope and Pthread Scheduling.

**Contention Scope:**
Describes how thread scheduling competition occurs.

| Type | Scope | Description |
|---|---|---|
| **PCS** (Process-Contention Scope) | Within the process | User-level threads compete for kernel threads within the same process. Thread library schedules. Used in M:M and M:1 models. |
| **SCS** (System-Contention Scope) | Across all threads | Kernel schedules kernel threads system-wide. Each thread competes against all threads on the system. Used in 1:1 model (Windows, Linux). |

**Pthread Scheduling:**
Pthreads allows specifying PCS or SCS during thread creation using `pthread_attr_setscope()`.

```c
pthread_attr_setscope(&attr, PTHREAD_SCOPE_SYSTEM);   // SCS
pthread_attr_setscope(&attr, PTHREAD_SCOPE_PROCESS);  // PCS
```

- `PTHREAD_SCOPE_SYSTEM` — SCS scheduling (all systems that implement 1:1 model must support this).
- `PTHREAD_SCOPE_PROCESS` — PCS scheduling (some systems don't support this; varies by OS).

On Linux and macOS (1:1 model): only SCS is supported — all threads compete system-wide.

---

### Q32. Calculate average waiting time and turnaround time using FCFS, SJF, Priority, and RR (Q=2ms).

**Given Data (all processes arrive at t=0; lower priority number = higher priority):**

| Process | Burst Time | Priority |
|---|---|---|
| P1 | 10 | 3 |
| P2 | 1 | 2 |
| P3 | 2 | 1 |
| P4 | 4 | 4 |

**Formulae:**
- **Turnaround Time (TAT)** = Completion Time − Arrival Time
- **Waiting Time (WT)** = TAT − Burst Time
- **Average WT** = Sum of all WTs / Number of processes

---

**1. FCFS (First-Come, First-Served) — Order: P1 → P2 → P3 → P4**

```
| P1 (0–10) | P2 (10–11) | P3 (11–13) | P4 (13–17) |
```

| Process | CT | TAT | WT |
|---|---|---|---|
| P1 | 10 | 10 | 0 |
| P2 | 11 | 11 | 10 |
| P3 | 13 | 13 | 11 |
| P4 | 17 | 17 | 13 |

- **Average WT = (0+10+11+13)/4 = 8.5 ms**
- **Average TAT = (10+11+13+17)/4 = 12.75 ms**

---

**2. SJF (Shortest Job First — Non-Preemptive) — Order: P2(1) → P3(2) → P4(4) → P1(10)**

```
| P2 (0–1) | P3 (1–3) | P4 (3–7) | P1 (7–17) |
```

| Process | CT | TAT | WT |
|---|---|---|---|
| P2 | 1 | 1 | 0 |
| P3 | 3 | 3 | 1 |
| P4 | 7 | 7 | 3 |
| P1 | 17 | 17 | 7 |

- **Average WT = (0+1+3+7)/4 = 2.75 ms** ← Optimal (minimum)
- **Average TAT = (1+3+7+17)/4 = 7.0 ms**

---

**3. Priority Scheduling (lowest number = highest priority) — Order: P3(1) → P2(2) → P1(3) → P4(4)**

```
| P3 (0–2) | P2 (2–3) | P1 (3–13) | P4 (13–17) |
```

| Process | CT | TAT | WT |
|---|---|---|---|
| P3 | 2 | 2 | 0 |
| P2 | 3 | 3 | 2 |
| P1 | 13 | 13 | 3 |
| P4 | 17 | 17 | 13 |

- **Average WT = (0+2+3+13)/4 = 4.5 ms**
- **Average TAT = (2+3+13+17)/4 = 8.75 ms**

---

**4. Round Robin (Time Quantum = 2ms)**

Execution sequence:

```
| P1(0-2) | P2(2-3) | P3(3-5) | P4(5-7) | P1(7-9) | P4(9-11) | P1(11-13) | P1(13-15) | P1(15-17) |
```

Step-by-step:
- t=0–2: P1 runs (rem=8)
- t=2–3: P2 runs 1ms only → **P2 done** at t=3
- t=3–5: P3 runs 2ms → **P3 done** at t=5
- t=5–7: P4 runs (rem=2)
- t=7–9: P1 runs (rem=6)
- t=9–11: P4 runs 2ms → **P4 done** at t=11
- t=11–13: P1 runs (rem=4)
- t=13–15: P1 runs (rem=2)
- t=15–17: P1 runs → **P1 done** at t=17

| Process | CT | TAT | WT |
|---|---|---|---|
| P1 | 17 | 17 | 17-10=7 |
| P2 | 3 | 3 | 3-1=2 |
| P3 | 5 | 5 | 5-2=3 |
| P4 | 11 | 11 | 11-4=7 |

- **Average WT = (7+2+3+7)/4 = 4.75 ms**
- **Average TAT = (17+3+5+11)/4 = 9.0 ms**

---

**Summary Comparison:**

| Algorithm | Avg Waiting Time | Avg Turnaround Time |
|---|---|---|
| FCFS | 8.5 ms | 12.75 ms |
| SJF | **2.75 ms ← Best** | 7.0 ms |
| Priority | 4.5 ms | 8.75 ms |
| Round Robin (Q=2) | 4.75 ms | 9.0 ms |

> SJF gives the **minimum average waiting time** for any given set of processes.

---

# MODULE 4 — Deadlocks & Memory Management

---

### Q33. What is a Deadlock? List and explain the necessary conditions for a deadlock situation.

**Definition:**
A **deadlock** is a situation where a set of processes are each waiting for a resource held by another process in the same set, creating a circular chain where **no process can ever proceed**.

**Formal:** A set of processes is deadlocked when **every process in the set is waiting for an event that can only be caused by another process in the same set**.

**Simple Example:** P1 holds R1, wants R2. P2 holds R2, wants R1. Neither can proceed → deadlock.

**Four Necessary Conditions (ALL four must hold simultaneously):**

| # | Condition | Explanation |
|---|---|---|
| **1. Mutual Exclusion** | At least one resource in non-sharable mode — only one process uses it at a time | Printer, tape drive cannot be shared |
| **2. Hold and Wait** | Process holds ≥1 resource AND is waiting to acquire additional resources held by others | P1 holds R1, waits for R2 |
| **3. No Preemption** | Resources cannot be forcibly taken away — released only voluntarily | OS cannot force P1 to give up R1 |
| **4. Circular Wait** | Set {P0,P1,...,Pn}: P0 waits for P1, P1 waits for P2, ..., Pn waits for P0 | Circular chain of waits |

> Breaking ANY ONE condition prevents deadlock.

---

### Q34. Explain Resource-Allocation Graph (RAG) with examples.

**RAG** is a directed graph that precisely describes deadlock:

**Components:**
- **Vertices:** Processes (circles P1, P2) and Resources (rectangles R1, R2)
- **Dots inside rectangles** = instances of that resource type
- **Request Edge (Pi → Rj):** Process Pi requests (waits for) an instance of Rj
- **Assignment Edge (Rj → Pi):** An instance of Rj is allocated to Pi

**Diagram:**
```
[P1] ──────────► [R1]     P1 requests R1
                  ↓
             [R1] ──────► [P2]    R1 is allocated to P2
[P2] ──────────► [R2]     P2 requests R2
[R2] ──────────► [P1]     R2 is allocated to P1
```
This shows a cycle: P1 → R1 → P2 → R2 → P1 → **DEADLOCK**

**Rules for deadlock from RAG:**

| Situation | Conclusion |
|---|---|
| **No cycle** in RAG | No deadlock |
| **Cycle + each resource has exactly 1 instance** | Deadlock **definitely exists** |
| **Cycle + resources have multiple instances** | Deadlock **may or may not exist** |

**Example with NO deadlock despite cycle:**
If resource R2 has 2 instances — one allocated to P1, one to P3 (not in cycle). P3 can release its R2 → P2 can proceed → cycle broken → **no deadlock**.

---

### Q35. Define Deadlock. Explain different methods to RECOVER from deadlock.

**Recovery from Deadlock:**
Once deadlock is detected, the system must break it. Two options:

**Option 1: Process Termination**

*Method A: Abort ALL deadlocked processes*
- Definitely breaks the cycle.
- Cost: All partial computation lost — must restart from scratch.

*Method B: Abort ONE process at a time until cycle is broken*
- After each abort, run detection algorithm again.
- Cost: High overhead (detection invoked repeatedly).

**Which process to terminate? (Cost factors):**
1. Priority of the process.
2. How long it has been computing and how much longer it needs.
3. Number and type of resources held.
4. Number of resources still needed to complete.
5. How many more processes will need to be terminated.
6. Interactive vs batch (interactive processes cost more to terminate).

**Option 2: Resource Preemption**
Resources are forcibly taken from victim processes and given to others until deadlock is broken.

Three issues:

| Issue | Question | Solution |
|---|---|---|
| **Victim Selection** | Which process/resource to preempt? | Minimize cost — consider resources held, time consumed |
| **Rollback** | What to do with preempted process? | Total rollback (abort + restart); or partial rollback to before it acquired the resource (needs checkpointing) |
| **Starvation** | Prevent same process always being victim? | Include number of rollbacks in cost factor; limit total rollbacks per process |

---

### Q36. Explain how deadlocks can be PREVENTED.

**Deadlock Prevention:** Negate at least one of the four necessary conditions so deadlock is structurally impossible.

**1. Preventing Mutual Exclusion:**
Make all resources sharable. **Problem:** Impossible for non-sharable resources (printers, tape drives). Read-only files are sharable; printers are not. **Conclusion:** Cannot eliminate this condition for all resources.

**2. Preventing Hold and Wait:**
**Protocol 1:** Process must request ALL needed resources before it begins execution.
**Protocol 2:** Process can request resources only when it has NONE. Must release all before requesting new ones.

**Disadvantages:**
- **Low resource utilization:** Resources held idle for long periods.
- **Starvation:** A process needing many popular resources may wait indefinitely.

**3. Preventing No Preemption:**
If a process holding resources requests more that are unavailable → all its current resources are preempted (released). The process restarts only when it can get all resources simultaneously.

**Applicable to:** Resources whose state can be saved (CPU, memory). **Not applicable to:** Printers, tape drives mid-operation.

**4. Preventing Circular Wait (Most Practical):**
Impose a total ordering F: R → N on all resource types. Each process requests resources only in **increasing order** of enumeration.

Example: F(tape)=1, F(disk)=5, F(printer)=12.
- A process holding disk(5) cannot request tape(1).
- This eliminates circular chains (would require F(R1) < F(R2) < ... < F(R1), a contradiction).

---

### Q37. Consider the snapshot — Apply Banker's Safety Algorithm. Is the system in safe state? Find safe sequence.

**Method (for any exam snapshot):**

**Step 1: Compute Need matrix:** Need[i] = Max[i] − Allocation[i]

**Step 2: Run Safety Algorithm:**
```
Work = Available
Finish[i] = false for all i

Repeat:
    Find i where: Finish[i]==false AND Need[i] ≤ Work
    If found:
        Work = Work + Allocation[i]
        Finish[i] = true
Until no more found

If all Finish[i]==true → SAFE; otherwise UNSAFE
```

**Classic Worked Example (5 processes P0–P4, resources A,B,C; Available=3,3,2):**

| P | Alloc(A,B,C) | Max(A,B,C) | Need(A,B,C) |
|---|---|---|---|
| P0 | 0,1,0 | 7,5,3 | 7,4,3 |
| P1 | 2,0,0 | 3,2,2 | 1,2,2 |
| P2 | 3,0,2 | 9,0,2 | 6,0,0 |
| P3 | 2,1,1 | 2,2,2 | 0,1,1 |
| P4 | 0,0,2 | 4,3,3 | 4,3,1 |

- P1: Need(1,2,2) ≤ Work(3,3,2) ✓ → Work=(5,3,2)
- P3: Need(0,1,1) ≤ Work(5,3,2) ✓ → Work=(7,4,3)
- P0: Need(7,4,3) ≤ Work(7,4,3) ✓ → Work=(7,5,3)
- P2: Need(6,0,0) ≤ Work(7,5,3) ✓ → Work=(10,5,5)
- P4: Need(4,3,1) ≤ Work(10,5,5) ✓ → Work=(10,5,7)

**All Finish=true → SAFE STATE. Safe Sequence = < P1, P3, P0, P2, P4 >**

*(For your exam's specific data: substitute the given values, follow the same steps, report the safe sequence.)*

---

### Q38. Discuss memory protection issues in contiguous memory allocation.

**Contiguous Memory Allocation:**
Each process occupies a single contiguous section of memory. Two mechanisms exist:

**Fixed-Size Partitioning:** Memory divided into fixed equal partitions. One process per partition.

**Variable-Size Partitioning:** Partitions sized to fit each process exactly. The OS maintains a table of free (holes) and occupied partitions.

**Memory Protection using Base and Limit Registers:**

```
Base Register  = smallest legal physical address of the process
Limit Register = size of the process's memory region

Legal addresses: Base ≤ address < Base + Limit
```

**Protection Mechanism:**
- Every logical address generated in user mode is checked: `Base ≤ address < Base + Limit`
- If address is **outside** range → **trap to OS** → fatal error (access violation)
- Base and limit registers loaded **only in kernel mode** (privileged instruction)

```
CPU generates address 100
Base = 300040, Limit = 120900
Check: 300040 ≤ 300040+100=300140 < 300040+120900=420940 ✓ → legal
```

**Issues in Contiguous Allocation:**

1. **External Fragmentation:** Free memory exists in scattered non-contiguous holes. Total free memory may be sufficient but no single hole is large enough. **50% rule:** With first-fit, statistical analysis shows ½ of N blocks lost to fragmentation.

2. **Internal Fragmentation:** Fixed-size partitions may be slightly larger than process needs → unused memory inside the partition.

3. **Compaction:** Move all processes together to create one large free hole. Only possible if relocation is dynamic (at execution time). Expensive — requires moving all processes.

**Memory Allocation Strategies:**
- **First-Fit:** Allocate first hole big enough. Fastest.
- **Best-Fit:** Allocate smallest hole big enough. Least leftover waste.
- **Worst-Fit:** Allocate largest hole. Leaves largest leftover; generally worst.

---

### Q39. What is Paging? Explain paging hardware with block diagram. Explain with TLB.

**Why Paging:**
Contiguous allocation suffers from **external fragmentation**. Paging allows a process's physical memory to be **non-contiguous** — eliminates external fragmentation.

**Basic Concept:**
- Physical memory → fixed-size **frames** (e.g., 4KB each)
- Logical memory → fixed-size **pages** (same size as frames)
- Page size = Frame size = power of 2
- OS maintains a **page table** per process: maps page number → frame number

**Address Translation:**
```
Logical Address = [Page number p | Page offset d]
                         ↓
                    Page Table
                         ↓ f = page_table[p]
Physical Address = [Frame number f | offset d]
                         ↓
                    Main Memory
```

**Paging Hardware Diagram:**
```
CPU → Logical Address (p, d)
              ↓
    p → Page Table (indexed by p)
              ↓ returns frame number f
    Physical Address = f × page_size + d
              ↓
         Main Memory
```

**TLB (Translation Lookaside Buffer):**
Paging requires 2 memory accesses per reference (1 for page table, 1 for actual data) — doubles access time. TLB is a small, fast hardware cache for page table entries.

- **TLB Hit:** Page found in TLB → only 1 memory access needed.
- **TLB Miss:** Not in TLB → access page table in memory (2 accesses) → update TLB.
- **TLB Flush:** On context switch, TLB is cleared (or tagged with ASID).

**Effective Access Time (EAT):**
```
EAT = α × (ε + m) + (1−α) × (ε + 2m)
where: α = TLB hit ratio, ε = TLB lookup time, m = memory access time
```
Example: α=0.80, ε=20ns, m=100ns → EAT = 0.80(120) + 0.20(220) = 96+44 = **140 ns**
(vs 200 ns without TLB — 30% improvement)

---

### Q40. Explain the structure of the Page Table — any two types (Hierarchical, Hashed, Inverted).

**Problem:** For a 32-bit system with 4KB pages → 1 million page table entries → 4MB page table per process. For 64-bit systems, even larger. Solution: three page table structures.

**1. Hierarchical (Two-Level) Page Table:**
Page the page table itself.
- 32-bit address with 4KB pages: 20-bit page number split into 10-bit outer index (p1) + 10-bit inner index (p2) + 12-bit offset (d).

```
Logical Address: [p1 | p2 | d]
                  ↓
Outer page table → Inner page table → Frame f
Physical Address = f × 4096 + d
```

- Outer table always small (1024 entries).
- Inner tables allocated only for pages actually in use → saves memory for sparse address spaces.
- 64-bit systems need 3 or more levels.

**2. Hashed Page Table:**
Used for address spaces **larger than 32 bits**.
- Hash the virtual page number → hash table slot.
- Each slot has a linked list (to handle collisions).
- Each element has: (virtual page number, frame number, next pointer).
- **Algorithm:** Hash virtual page → check linked list → find match → return frame number.
- Lookup: O(1) average.

**3. Inverted Page Table:**
One entry per **physical frame** (not per logical page).
- Each entry: (PID, virtual page number) of the process using that frame.
- Total entries = number of physical frames (fixed, independent of number of processes).

**Algorithm:**
```
Logical address (pid, p, d)
→ Search inverted table for entry (pid, p)
→ Found at entry i → physical address = (i, d)
→ Not found → illegal address → trap
```

**Advantages:** Greatly reduces memory for page table (one global table vs one per process).
**Disadvantages:** Slow lookup (search entire table); shared memory difficult (one physical frame → one virtual address entry).

| Type | Best For | Lookup | Shared Memory |
|---|---|---|---|
| Hierarchical | 32-bit | Multi-access | Easy |
| Hashed | >32-bit | O(1) avg | Moderate |
| Inverted | Large physical memory | O(n) worst | Difficult |

---

### Q41. Explain different methods and algorithms used to AVOID deadlock (Banker's Algorithm).

**Deadlock Avoidance Key Idea:**
OS requires advance information: each process declares the **maximum number of resources** it may need. OS grants requests only if resulting state is **safe**.

**Safe State:**
A state is safe if a **safe sequence** exists — an ordering of processes such that for each Pi, its remaining needs can be satisfied by currently available resources plus resources held by all processes before Pi in the sequence.

```
Safe → Definitely no deadlock
Unsafe → Deadlock possible (but not guaranteed)
```

**Banker's Algorithm (Multiple Instances per Resource):**

Data structures (n processes, m resource types):
- **Available[m]:** available instances of each resource type
- **Max[n][m]:** maximum demand of each process
- **Allocation[n][m]:** currently allocated
- **Need[n][m] = Max − Allocation**

**Safety Algorithm:**
```
Work = Available; Finish[i] = false for all i
Repeat:
    Find i: Finish[i]==false AND Need[i] ≤ Work
    If found: Work += Allocation[i]; Finish[i] = true
Until no such i
If all Finish[i]==true → SAFE; else UNSAFE
```

**Resource-Request Algorithm (when Pi requests Request):**
1. If Request > Need → error (exceeded maximum claim)
2. If Request > Available → wait (not enough resources)
3. Simulate: Available -= Request; Allocation[i] += Request; Need[i] -= Request
4. Run Safety Algorithm → if SAFE: grant; if UNSAFE: restore old state, Pi waits

---

### Q42. Apply Banker's Algorithm to find the Need Matrix and Safe Sequence.

**Given Data (5 Processes, 3 Resource Types):**

| Process | Allocation (R1,R2,R3) | Max (R1,R2,R3) |
|---|---|---|
| P1 | 0, 1, 0 | 7, 5, 3 |
| P2 | 2, 0, 0 | 3, 2, 2 |
| P3 | 3, 0, 2 | 9, 0, 2 |
| P4 | 2, 1, 1 | 2, 2, 2 |
| P5 | 0, 0, 2 | 4, 3, 3 |

**Available = (3, 3, 2)**

---

**Step i) Calculate Need Matrix:**

**Formula: Need[i] = Max[i] − Allocation[i]**

| Process | Need (R1, R2, R3) | Calculation |
|---|---|---|
| P1 | **7, 4, 3** | (7−0, 5−1, 3−0) |
| P2 | **1, 2, 2** | (3−2, 2−0, 2−0) |
| P3 | **6, 0, 0** | (9−3, 0−0, 2−2) |
| P4 | **0, 1, 1** | (2−2, 2−1, 2−1) |
| P5 | **4, 3, 1** | (4−0, 3−0, 3−2) |

---

**Step ii) Safety Algorithm — Is system in a safe state?**

Initialize: **Work = Available = (3, 3, 2)**, Finish = [F, F, F, F, F]

| Step | Try Process | Need ≤ Work? | Work after execution |
|---|---|---|---|
| 1 | **P2**: Need(1,2,2) ≤ (3,3,2) | ✅ YES | (3,3,2)+(2,0,0) = **(5,3,2)** |
| 2 | **P4**: Need(0,1,1) ≤ (5,3,2) | ✅ YES | (5,3,2)+(2,1,1) = **(7,4,3)** |
| 3 | **P1**: Need(7,4,3) ≤ (7,4,3) | ✅ YES | (7,4,3)+(0,1,0) = **(7,5,3)** |
| 4 | **P3**: Need(6,0,0) ≤ (7,5,3) | ✅ YES | (7,5,3)+(3,0,2) = **(10,5,5)** |
| 5 | **P5**: Need(4,3,1) ≤ (10,5,5) | ✅ YES | (10,5,5)+(0,0,2) = **(10,5,7)** |

All processes finish → **System IS in a safe state.**

**✅ Safe Sequence: < P2 → P4 → P1 → P3 → P5 >**

> Note: Other valid sequences (e.g., ⟨P4, P2, P5, P1, P3⟩) may also exist depending on tie-breaking.

📌 **Key Points for Banker's Algorithm:**
- Need = Max − Allocation (always compute this first)
- Work starts = Available resources
- At each step: find any process whose Need ≤ Work
- After selecting, Work = Work + Allocation of that process (it releases resources)
- If all processes finish → Safe state; otherwise → Unsafe state (but not deadlock yet)

---

### Q43. Apply Banker's Algorithm (4 Resources) — Find Need Matrix, Safe Sequence, and whether a Resource Request can be granted.

**Given Data (5 Processes P0–P4, 4 Resource Types: A, B, C, D):**

**Available = (1, 5, 2, 0)**

| Process | Allocation (A,B,C,D) | Max (A,B,C,D) |
|---|---|---|
| P0 | 0, 0, 1, 2 | 0, 0, 1, 2 |
| P1 | 1, 0, 0, 0 | 1, 7, 5, 0 |
| P2 | 1, 3, 5, 4 | 2, 3, 5, 6 |
| P3 | 0, 6, 3, 2 | 0, 6, 5, 2 |
| P4 | 0, 0, 1, 4 | 0, 6, 5, 6 |

---

**a) Calculate the Need Matrix (Need = Max − Allocation):**

| Process | Need (A, B, C, D) | Calculation |
|---|---|---|
| P0 | **0, 0, 0, 0** | (0−0, 0−0, 1−1, 2−2) |
| P1 | **0, 7, 5, 0** | (1−1, 7−0, 5−0, 0−0) |
| P2 | **1, 0, 0, 2** | (2−1, 3−3, 5−5, 6−4) |
| P3 | **0, 0, 2, 0** | (0−0, 6−6, 5−3, 2−2) |
| P4 | **0, 6, 4, 2** | (0−0, 6−0, 5−1, 6−4) |

---

**b) Is the system in a safe state? Find the safe sequence.**

**Work = Available = (1, 5, 2, 0)** | Finish = [F, F, F, F, F]

| Step | Process | Need ≤ Work? | Work after (Work + Allocation) |
|---|---|---|---|
| 1 | **P0** | (0,0,0,0) ≤ (1,5,2,0) ✅ | (1,5,2,0)+(0,0,1,2) = **(1,5,3,2)** |
| 2 | **P2** | (1,0,0,2) ≤ (1,5,3,2) ✅ | (1,5,3,2)+(1,3,5,4) = **(2,8,8,6)** |
| 3 | **P3** | (0,0,2,0) ≤ (2,8,8,6) ✅ | (2,8,8,6)+(0,6,3,2) = **(2,14,11,8)** |
| 4 | **P4** | (0,6,4,2) ≤ (2,14,11,8) ✅ | (2,14,11,8)+(0,0,1,4) = **(2,14,12,12)** |
| 5 | **P1** | (0,7,5,0) ≤ (2,14,12,12) ✅ | (2,14,12,12)+(1,0,0,0) = **(3,14,12,12)** |

All processes finish → **System IS in a safe state.**

**✅ Safe Sequence: < P0 → P2 → P3 → P4 → P1 >**

---

**c) Request from P1 for (0, 4, 2, 0) — Can it be granted?**

**3-step Resource-Request Algorithm:**

**Step 1:** Check Request ≤ Need(P1)
- (0,4,2,0) ≤ (0,7,5,0) → **✅ True**

**Step 2:** Check Request ≤ Available
- (0,4,2,0) ≤ (1,5,2,0) → **✅ True**

**Step 3:** Pretend to allocate and run Safety Algorithm:
- New Available = (1,5,2,0) − (0,4,2,0) = **(1,1,0,0)**
- P1 New Allocation = (1,0,0,0) + (0,4,2,0) = **(1,4,2,0)**
- P1 New Need = (0,7,5,0) − (0,4,2,0) = **(0,3,3,0)**

**Safety check with new Available = (1,1,0,0):**

| Step | Process | Need ≤ Work? | Work after |
|---|---|---|---|
| 1 | **P0** | (0,0,0,0) ≤ (1,1,0,0) ✅ | **(1,1,1,2)** |
| 2 | **P2** | (1,0,0,2) ≤ (1,1,1,2) ✅ | **(2,4,6,6)** |
| 3 | **P3** | (0,0,2,0) ≤ (2,4,6,6) ✅ | **(2,10,9,8)** |
| 4 | **P4** | (0,6,4,2) ≤ (2,10,9,8) ✅ | **(2,10,10,12)** |
| 5 | **P1** | (0,3,3,0) ≤ (2,10,10,12) ✅ | **(3,14,12,12)** |

Safe state found after granting request.

**✅ Conclusion: Request from P1 for (0,4,2,0) CAN be granted immediately.**

---

📌 **Key Points — Banker's Algorithm (4-Resource version):**
- Same method works for any number of resource types — just extend the vectors
- Need = Max − Allocation (compute this first, always)
- Resource-Request Algorithm: 3 checks before granting → (1) ≤ Need, (2) ≤ Available, (3) Safety check after pretend-allocation
- If safety check passes after pretend-allocation → grant the request
- If safety check fails → process must wait (unsafe state)

---

# MODULE 5 — Virtual Memory & File Systems

---

### Q44. What is a page fault? Explain the steps involved in handling a page fault.

**Page Fault:**
A page fault occurs when a process accesses a page whose page table entry has the **valid-invalid bit = 'i'** (page is not in physical memory). This triggers a hardware trap to the OS.

**6 Steps to Handle a Page Fault:**

**Step 1 — CHECK:**
MMU detects invalid bit → generates page fault trap → control transfers to OS.
OS checks internal table (PCB) to determine: is this a truly illegal address or just a page not in memory?

**Step 2 — VALIDATE:**
If illegal reference (out-of-bounds, wrong access type) → terminate the process.
If page is valid but just not in memory → proceed to bring it in.

**Step 3 — FIND FREE FRAME:**
OS locates a free physical frame. If no free frame → page replacement algorithm selects a **victim frame**; if victim is dirty (modified), write it to disk first.

**Step 4 — DISK READ (Swap In):**
OS schedules a disk I/O operation to read the required page from backing store (swap space) into the free frame.

**Step 5 — UPDATE PAGE TABLE:**
After disk I/O completes:
- Set frame number for the page entry.
- Change the valid-invalid bit from 'i' → 'v'.

**Step 6 — RESTART INSTRUCTION:**
Restart the instruction that caused the page fault. Process resumes as if the page was always in memory.

```
CPU → Page reference → Page table (bit=i?) → Page Fault Trap
          ↓
OS: Is it legal? → Find/free frame → Read from disk
          ↓
Update page table (v bit) → Restart instruction
```

---

### Q45. What is demand paging? Explain the steps in handling page faults. (with EAT)

**Demand Paging:**
A virtual memory technique where pages are brought into memory **only when they are actually needed** — a "lazy loading" strategy. Unlike full swapping (entire process), demand paging swaps individual pages.

**Key Principle:** Never bring a page into memory until it is required.

**Lazy Pager / Swapper:**
- **Swapper** = moves entire processes between memory and disk.
- **Pager** = moves individual pages (used in demand paging).

**Valid-Invalid Bit:**
- `v` (valid) = page is in memory and is legal.
- `i` (invalid) = page is NOT in memory (on disk) OR is an illegal address.

**Pure Demand Paging:** Process starts with 0 pages in memory. Page faults occur as each page is first accessed.

**Hardware Required:** Page table with valid-invalid bit + secondary storage (backing store).

**Effective Access Time (EAT):**
```
EAT = (1 − p) × memory_access_time + p × page_fault_service_time
```
- p = page fault rate (probability of fault per access)

Example: p = 1/1000, ma = 200ns, page_fault_service = 8ms = 8,000,000ns:
EAT = (0.999)(200) + (0.001)(8,000,000) = 200 + 8000 = **8,200 ns ≈ 41× slower!**

→ Page fault rate MUST be kept very low for acceptable performance.

*(For page fault handling steps — see Q44 above.)*

---

### Q46. Consider the page reference string — Determine page faults using FIFO, Optimal, and LRU. Which is most efficient?

*(Reference string: 7,0,1,2,0,3,0,4,2,3,0,3,2,1,2,0,7,1,1,0 | 3 frames)*

**FIFO (Replace the oldest page):**

| Ref | F1 | F2 | F3 | F? |
|---|---|---|---|---|
| 7 | 7 | - | - | F |
| 0 | 7 | 0 | - | F |
| 1 | 7 | 0 | 1 | F |
| 2 | 2 | 0 | 1 | F (evict 7) |
| 0 | 2 | 0 | 1 | H |
| 3 | 2 | 3 | 1 | F (evict 0) |
| 0 | 2 | 3 | 0 | F (evict 1) |
| 4 | 4 | 3 | 0 | F (evict 2) |
| 2 | 4 | 2 | 0 | F (evict 3) |
| 3 | 4 | 2 | 3 | F (evict 0) |
| 0 | 0 | 2 | 3 | F (evict 4) |
| 3 | 0 | 2 | 3 | H |
| 2 | 0 | 2 | 3 | H |
| 1 | 0 | 1 | 3 | F (evict 2) |
| 2 | 0 | 1 | 2 | F (evict 3) |
| 0 | 0 | 1 | 2 | H |
| 7 | 7 | 1 | 2 | F (evict 0) |
| 1 | 7 | 1 | 2 | H |
| 1 | 7 | 1 | 2 | H |
| 0 | 7 | 0 | 2 | F (evict 1) |

**FIFO: 13 page faults, 7 hits. Miss ratio = 13/20 = 65%, Hit ratio = 35%**
Note: FIFO suffers from **Belady's Anomaly** (more frames can increase faults).

**OPT (Replace page not used for longest time in future):**
Look ahead in reference string; replace page whose next use is furthest away.
Standard result for this string: **OPT = 9 page faults** (fewest of all algorithms; not implementable in practice — used as benchmark).

**LRU (Replace least recently used page — look backward):**
Replace the page that has not been used for the longest time.
Standard result for this string: **LRU = 12 page faults**.
- No Belady's Anomaly (stack algorithm).
- Good approximation to OPT.

**Comparison:**

| Algorithm | Page Faults | Belady's Anomaly | Implementable? |
|---|---|---|---|
| FIFO | 15 (std) / 13 (this string) | Yes | Yes |
| OPT | 9 | No | No (needs future knowledge) |
| LRU | 12 | No | Yes (with hardware support) |

**Most efficient: OPT** (fewest faults) but not implementable. **LRU** is the best practical algorithm.

---

### Q47. Define Paging. Explain the structure of the page table with a suitable diagram.

**Paging Definition:**
Paging is a memory management scheme that permits a process's physical address space to be **non-contiguous**. Physical memory is divided into fixed-size **frames**; logical memory into same-size **pages**. The OS keeps a page table per process to map pages to frames.

**Why:** Eliminates external fragmentation; only internal fragmentation (≤ page_size − 1 bytes in last page).

**Page Table Structure:**
```
Logical Address (n bits):
┌───────────────────┬─────────────┐
│   Page Number     │   Offset    │
│   (n-m bits)      │   (m bits)  │
└───────────────────┴─────────────┘
         ↓                 ↓
    Page Table          combined
         ↓
   Frame Number (f)
         ↓
Physical Address:
┌───────────────────┬─────────────┐
│   Frame Number    │   Offset    │
│       (f)         │   (m bits)  │
└───────────────────┴─────────────┘
```

**Page Table Entry contains:**
- **Frame number** (most important field)
- **Valid-Invalid bit:** v = page in memory; i = not in memory (used in demand paging)
- **Protection bits:** read-only, read-write, execute-only
- **Reference bit:** set when page is accessed (used for page replacement)
- **Dirty/Modify bit:** set when page is modified (page replacement optimization)

**Page table stored in main memory;** PTBR (Page Table Base Register) points to it; PTLR (Page Table Length Register) gives its size.

*(For structures like hierarchical/hashed/inverted — see Q40.)*

---

### Q48. Write a short note on Copy-on-Write (COW).

**Definition:**
Copy-on-Write is an optimization for `fork()`. When a parent creates a child process, instead of immediately copying all pages, both parent and child **share the same pages in memory**. Pages are marked as **copy-on-write**.

**Key Rule:** A copy of the shared page is made **only when** either process tries to **write** to that page.

**Steps:**
1. `fork()` creates child — both share pages A, B, C (all marked COW).
2. Child tries to **write** to page C (e.g., modify its stack).
3. OS detects write to a COW page → creates a **private copy of page C** for the child.
4. Child modifies its own copy; parent still has original page C unchanged.
5. Pages A and B remain shared (neither process wrote to them).

**Diagram:**
```
Before write:           After child writes to page C:
Parent  Child           Parent        Child
  ↓       ↓               ↓             ↓
 Page A (shared)         Page A      Page A (shared)
 Page B (shared)         Page B      Page B (shared)
 Page C (shared)         Page C      Copy of Page C
```

**Benefits:**
- Only modified pages are copied — fast `fork()`.
- If child calls `exec()` immediately after `fork()`, nothing is copied at all — huge performance gain.

**Zero-on-Fill Demand:** New pages from the free pool are zero-filled (erased) for security — prevents data leakage from previous processes.

---

### Q49. Discuss the need for page replacement and different page replacement methods.

**Need for Page Replacement:**
When no free frames exist in memory and a page fault occurs, the OS must **evict** an existing page (victim frame) to make room for the new page. The choice of which page to evict determines performance.

**Dirty/Modify Bit Optimization:**
- **Dirty bit = 0 (clean page):** Not modified since loading → can discard without writing to disk (disk copy is current) → only 1 disk operation (read new page).
- **Dirty bit = 1 (modified page):** Must write to disk before replacing → 2 disk operations. Always prefer clean victims to minimize I/O.

**Page Replacement Algorithms:**

**1. FIFO:** Replace the page that has been in memory the longest. Simple but suffers from **Belady's Anomaly** (more frames can increase faults).

**2. Optimal (OPT):** Replace the page that will not be used for the longest time in the future. Lowest fault rate but **not implementable** (requires future knowledge). Used as benchmark.

**3. LRU (Least Recently Used):** Replace the page not used for the longest time in the past. Good approximation to OPT. **Stack algorithm** — no Belady's Anomaly. Requires hardware support (counter or stack per page).

**4. Second-Chance (Clock):** FIFO with a reference bit. If victim's reference bit=1, give it a "second chance" (clear bit, move to end of queue). Replace first page with bit=0. Approximates LRU cheaply.

**5. Enhanced Second-Chance:** Uses (reference bit, modify bit) pair. Prefer class (0,0) — clean, not recently used — as victim. Avoids expensive disk writes.

**Summary:**

| Algorithm | Faults (3 frames, std string) | Belady's | Implementable |
|---|---|---|---|
| FIFO | 15 | Yes | Yes |
| OPT | 9 | No | No |
| LRU | 12 | No | Yes |
| Second-Chance | ~13-14 | No | Yes (cheap) |

---

### Q50. Define File. List and explain file attributes. Explain various operations on a file.

**Definition of File:**
A **file** is a named collection of related information stored on secondary storage. From the user's view, a file is the smallest unit of logical secondary storage — data cannot be written to secondary storage unless it is within a file.

**File Attributes (7):**

| Attribute | Description |
|---|---|
| **Name** | Human-readable symbolic name — only info kept in human-readable form |
| **Identifier** | Unique non-human-readable tag (number) identifying the file in the file system |
| **Type** | Needed for systems supporting different types (.exe, .txt, .jpg, .mp4) |
| **Location** | Pointer to device and location on device |
| **Size** | Current size in bytes/words/blocks; may include maximum allowed |
| **Protection** | Access-control info — who can read, write, execute |
| **Time, Date, User ID** | Creation time, last modification, last use — for security and monitoring |

Stored in the **directory structure** on disk.

**File Operations (6 Basic):**

| Operation | Description |
|---|---|
| **Create** | Allocate space in file system; create directory entry |
| **Write** | System call with file name + data; write pointer tracks current position; updated after each write |
| **Read** | System call with file name + destination buffer; read pointer tracks position; updated after each read |
| **Reposition (Seek)** | Move current file-position pointer to given value without I/O; also called file seek |
| **Delete** | Find directory entry; release all file space (return to free list); erase directory entry |
| **Truncate** | Delete file contents, reset size to 0, keep all attributes; release space |

**Open File Table:**
To avoid searching directory for every file operation, OS maintains:
- **Per-process table:** Tracks files each process has open (current file pointer, access rights, process-specific data).
- **System-wide table:** One entry per open file — file location on disk, file size, open count (how many processes have this file open).

---

### Q51. Write a note on file access methods.

**Three File Access Methods:**

**1. Sequential Access:**
Process information record-by-record in order.
```
read_next()   → read next record, advance pointer
write_next()  → write to end, advance pointer
reset()       → rewind to beginning
```
- Cannot jump to specific position without going through intermediate records.
- Natural for tapes; used for text files, compilers.
- Simplest and most common.

**2. Direct Access (Relative Access):**
File made of fixed-length logical records. Any record can be accessed in any order.
```
read(n)   → read block n
write(n)  → write to block n
(n = relative block number, starting from 0)
```
- No restriction on order; can jump directly to any record.
- Natural for disk-based files.
- Used in databases, airline reservation systems, virtual memory.

**3. Index-Based Access:**
Built on top of direct access using an **index file**.
- Index contains pointers to various blocks of the main file.
- To find a record: search index → get block address → use direct access.
- For very large files: two-level index (index of indices).
- Used in databases, ISAM (Indexed Sequential Access Method).

---

### Q52. Explain various directory structures with neat diagrams.

**1. Single-Level Directory:**
All files in one directory; all files must have unique names.
```
Directory: [file1] [file2] [file3] [file4] [file5]
```
**Pros:** Simple. **Cons:** Naming conflicts when multiple users; hard to group files.

**2. Two-Level Directory:**
Separate directory per user — MFD (Master File Directory) + UFD (User File Directory).
```
MFD:      [User1]      [User2]      [User3]
            ↓              ↓              ↓
UFD1:  [f1][f2][f3]  UFD2:[f1][f4]  UFD3:[f2][f5]
```
**Pros:** No name conflicts between users. **Cons:** Users isolated — cannot easily cooperate or share files.

**3. Tree-Structured Directory (Most Common):**
Hierarchical tree with root. Any depth of subdirectories.
```
        root
       / | \
   home  etc  bin
   / \    |
alice bob  passwd
  |
docs  code
```
- **Absolute path:** /home/alice/docs
- **Relative path:** docs (from /home/alice)
- **Pros:** Scalable, logical organization. **Cons:** Prohibits direct sharing of files.

**4. Acyclic-Graph Directory:**
Extends tree to allow **shared files and subdirectories** via links — no cycles.
- **Hard link:** Another name for same file (same inode/disk address)
- **Symbolic link (soft link):** Directory entry containing path to another file

**Problem:** Dangling pointers if original file deleted while links still exist.
**Solution:** Reference counting — delete file only when count reaches 0.

**Pros:** File sharing. **Cons:** Multiple path names; dangling pointer issue.

**5. General Graph Directory:**
Allows cycles — more flexible. Needs **garbage collection** to handle unreachable cycles and circular references. Used theoretically; rare in practice.

---

### Q53. What is a File? Explain file mounting.

**File:** *(See Q50 for full definition and attributes.)*

**File System Mounting:**
Before a file system can be accessed by processes, it must be **mounted** — attached to the system's existing directory tree.

**Key Terms:**
- **Mount Point:** The location in the existing directory tree where the new file system is to be attached.
- After mounting, the new file system appears as part of the existing tree.

**Mounting Procedure:**
```
1. OS receives: device name (e.g., /dev/disk2) + mount point (e.g., /mnt/usb)
2. OS verifies: reads device directory to verify it has a valid file system
3. OS notes: a file system is now mounted at the given mount point
4. All future accesses to /mnt/usb go to the mounted file system
```

**Example:**
- Existing tree has `/users/bill` and `/users/fred`.
- A separate disk has directories `sue` and `jane`.
- After mounting the disk at `/users`: the directory now shows bill, fred, sue, jane.
- After unmounting: `/users` returns to showing only bill and fred.

**Key Rule:** A file must be **opened** before use. A file system must be **mounted** before it can be accessed.

---

### Q54. Write a note on File Sharing.

**File Sharing:**
In multi-user systems, allowing users to share files is essential for collaboration and efficiency.

**Owner and Group Model (UNIX):**

| Concept | Description |
|---|---|
| **Owner** | User who created the file; has most control — can change attributes, grant/revoke access |
| **Group** | A subset of users sharing a common need — access rights applied to all group members |

- Owner and group IDs stored with file attributes in the directory.
- Owner can set permissions for: (1) themselves (owner), (2) group members, (3) everyone else (universe).

**UNIX Permission Model (rwxrwxrwx — 9 bits):**
```
rwx rwx rwx
 ↑   ↑   ↑
Owner Group Universe
r=read, w=write, x=execute
```

**Remote File Sharing (Across Networks):**

| Method | Description |
|---|---|
| **FTP** | Manual transfer between machines; user explicitly uploads/downloads |
| **DFS (Distributed File System)** | Remote directories visible automatically from local machine; transparent to user |
| **NFS (Network File System)** | UNIX standard; server exports file systems; client mounts them remotely |

**Consistency Semantics:**
Defines when writes by one user are visible to other users of the same shared file:
- **UNIX Semantics:** Writes immediately visible to all other processes that have file open.
- **Session Semantics (AFS):** Writes visible only after the file is closed — others see old version until session ends.
- **Immutable-Shared Semantics:** Once declared shared, file cannot be modified at all.

---

### Q55. Explain different allocation methods for files.

*(See Module 5 Q31 in original — included here with full detail)*

**Disk space allocated to files in three ways:**

**1. Contiguous Allocation:**
Each file occupies **contiguous (adjacent) blocks** on disk.
- Directory entry: (starting block address, length)
- Example: File A starts at block 0, length 3 → occupies blocks 0, 1, 2

**Advantages:**
- Simple; only start + length needed.
- Sequential access efficient (no head movement within file).
- Direct access: block i of file starting at b → disk block b+i.

**Disadvantages:**
- **External fragmentation:** Free space scattered; hard to find contiguous space for large files.
- **No growth:** File size must be known at creation; difficult to extend.

**2. Linked Allocation:**
Each file is a **linked list of disk blocks**. Each block contains a pointer to the next block.
- Directory entry: first block address only.

```
File: Block 9 → Block 16 → Block 1 → Block 10 → NULL
```

**Advantages:**
- No external fragmentation — any free block can be used anywhere.
- Files can grow easily — just add blocks anywhere.

**Disadvantages:**
- **No direct access** — must follow links sequentially to reach block i.
- Pointer overhead (part of each block used for pointer).
- **FAT (File Allocation Table):** Variation where all pointers stored in a separate table at disk start → faster random access.

**3. Indexed Allocation:**
Each file has its own **index block** containing pointers to all its data blocks.
- Directory entry: index block address.

```
Index Block: [ptr→5] [ptr→9] [ptr→3] [ptr→14] [ptr→...]
```

**Advantages:**
- Supports **direct access** — block i at index_block[i].
- No external fragmentation.

**Disadvantages:**
- Entire index block needed even for small files (overhead).
- Index block size limits maximum file size.

**UNIX Inode (Combined Scheme):**
```
Inode:
  12 direct pointers    → point directly to data blocks
  1 single indirect     → block containing 256 pointers → 256 data blocks
  1 double indirect     → block of 256 → each pointing to 256 data blocks
  1 triple indirect     → supports very large files
```
Supports small files efficiently (12 direct) and very large files (triple indirect).

**Comparison:**

| Method | External Frag | Direct Access | Growth | Used In |
|---|---|---|---|---|
| Contiguous | Yes | Yes | No | CD-ROMs |
| Linked | No | No (sequential) | Yes | FAT filesystem |
| Indexed | No | Yes | Yes (limited by index) | UNIX (inode) |

---

### Q56. Consider page reference string: 7,0,1,2,0,3,0,4,2,3,0,3,2,1,2,0,1,7,0,1 with 3 frames. Find page faults using FIFO and LRU.

**Reference String:** 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1
**Frames = 3**

**Formulae:**
- **Page Fault (F):** Page not in any frame → load it (replace if all frames full)
- **Hit (H):** Page already in a frame → no page fault

---

**1. FIFO Algorithm (First-In, First-Out)**

Replace the page that was **loaded earliest** into memory.

| Ref | Frame 1 | Frame 2 | Frame 3 | Fault? | Evicted |
|---|---|---|---|---|---|
| 7 | 7 | — | — | **F** | — |
| 0 | 7 | 0 | — | **F** | — |
| 1 | 7 | 0 | 1 | **F** | — |
| 2 | 2 | 0 | 1 | **F** | 7 |
| 0 | 2 | 0 | 1 | H | — |
| 3 | 2 | 3 | 1 | **F** | 0 |
| 0 | 2 | 3 | 0 | **F** | 1 |
| 4 | 4 | 3 | 0 | **F** | 2 |
| 2 | 4 | 2 | 0 | **F** | 3 |
| 3 | 4 | 2 | 3 | **F** | 0 |
| 0 | 0 | 2 | 3 | **F** | 4 |
| 3 | 0 | 2 | 3 | H | — |
| 2 | 0 | 2 | 3 | H | — |
| 1 | 0 | 1 | 3 | **F** | 2 |
| 2 | 0 | 1 | 2 | **F** | 3 |
| 0 | 0 | 1 | 2 | H | — |
| 1 | 0 | 1 | 2 | H | — |
| 7 | 7 | 1 | 2 | **F** | 0 |
| 0 | 7 | 0 | 2 | **F** | 1 |
| 1 | 7 | 0 | 1 | **F** | 2 |

### ✅ Total FIFO Page Faults = **15**

---

**2. LRU Algorithm (Least Recently Used)**

Replace the page that has **not been used for the longest time**.

| Ref | Frame 1 | Frame 2 | Frame 3 | Fault? | Evicted |
|---|---|---|---|---|---|
| 7 | 7 | — | — | **F** | — |
| 0 | 7 | 0 | — | **F** | — |
| 1 | 7 | 0 | 1 | **F** | — |
| 2 | 2 | 0 | 1 | **F** | 7 (LRU) |
| 0 | 2 | 0 | 1 | H | — |
| 3 | 2 | 0 | 3 | **F** | 1 (LRU) |
| 0 | 2 | 0 | 3 | H | — |
| 4 | 4 | 0 | 3 | **F** | 2 (LRU) |
| 2 | 4 | 0 | 2 | **F** | 3 (LRU) |
| 3 | 3 | 0 | 2 | **F** | 4 (LRU) |
| 0 | 3 | 0 | 2 | H | — |
| 3 | 3 | 0 | 2 | H | — |
| 2 | 3 | 0 | 2 | H | — |
| 1 | 3 | 1 | 2 | **F** | 0 (LRU) |
| 2 | 3 | 1 | 2 | H | — |
| 0 | 0 | 1 | 2 | **F** | 3 (LRU) |
| 1 | 0 | 1 | 2 | H | — |
| 7 | 0 | 1 | 7 | **F** | 2 (LRU) |
| 0 | 0 | 1 | 7 | H | — |
| 1 | 0 | 1 | 7 | H | — |

### ✅ Total LRU Page Faults = **12**

---

**Summary Comparison:**

| Algorithm | Page Faults | Page Hits |
|---|---|---|
| FIFO | **15** | 5 |
| LRU | **12** | 8 |

> **LRU performs better than FIFO** for this reference string. LRU approximates OPT (optimal) and does NOT suffer from Belady's anomaly (unlike FIFO).

📌 **Key Points — Page Replacement:**
- FIFO: simple queue; oldest page replaced; suffers Belady's anomaly
- LRU: least recently used replaced; needs hardware support (counter/stack); no Belady's anomaly
- OPT: theoretical best; replace page not used for longest time in future; not implementable
- Page fault rate formula: EAT = (1−p)×ma + p×page_fault_service_time

---

# QUICK REVISION TABLE — All 5 Modules

| Module | Topic | Key Fact |
|---|---|---|
| M1 | OS = intermediary + resource allocator + control program | Mode bit: 0=kernel, 1=user |
| M1 | Bootstrap in ROM; OS interrupt-driven | Interrupt vector stores ISR addresses |
| M1 | DMA: bulk transfer, 1 interrupt/block | SMP: all processors peers |
| M1 | 5 system call categories | Dual mode: privileged instructions kernel-only |
| M2 | Process = program in execution; 5 states | Only 1 process Running per CPU |
| M2 | PCB: state, PID, PC, registers, memory, scheduling, I/O | Context switch = pure overhead |
| M2 | 3 schedulers: long (job), short (CPU), medium (swapper) | Short-term invoked every few ms |
| M2 | Thread: ID+PC+registers+stack; shares code/data/files | 4 benefits: responsiveness, sharing, economy, scalability |
| M2 | M:1 (green threads), 1:1 (Win/Linux), M:M (HP-UX) | 3 thread libs: Pthreads, Win32, Java |
| M3 | FCFS: convoy effect; SJF: optimal avg WT; RR: fairness | WT = TAT − BT; TAT = CT − AT |
| M3 | Priority: starvation → solution is aging | Dispatcher: context switch + user mode + jump |
| M3 | Critical section: ME + Progress + Bounded Wait | Peterson: flag[] + turn (2 processes) |
| M3 | Semaphore: wait(S)/signal(S); binary=mutex; counting=resource | No busy waiting: block() + wakeup() |
| M3 | Bounded Buffer: mutex+full+empty; R-W: rw_mutex+mutex+readcount | Dining Philosophers: deadlock by all grabbing left |
| M4 | Deadlock: 4 conditions (ME, H&W, No-Preempt, Circular Wait) | ALL 4 must hold simultaneously |
| M4 | RAG: cycle + single instance = definite deadlock | Cycle + multiple instances = maybe |
| M4 | Need = Max − Allocation; Safety Algorithm finds safe sequence | Banker's: simulate then safety check |
| M4 | Recovery: terminate (all or one-by-one) OR preempt resources | 3 preemption issues: victim, rollback, starvation |
| M4 | Prevention: break any one of 4 conditions | Circular wait prevention: total ordering |
| M4 | Paging: page/frame, page table, TLB; EAT = α(ε+m)+(1-α)(ε+2m) | No external fragmentation; small internal |
| M4 | First-Fit fastest; Best-Fit most space-efficient; Worst-Fit worst | External frag: scattered holes; Internal: inside partition |
| M5 | Demand paging: lazy pager; v=in memory; i=on disk | EAT = (1-p)×ma + p×pfs; even p=1/1000 → 40× slowdown |
| M5 | Page fault: 6 steps: Check→Validate→Frame→Read→Update→Restart | Dirty bit: 0=clean (save 1 write); 1=modified |
| M5 | COW: fork() shares pages; copy only on write | Zero-on-fill for security |
| M5 | FIFO: Belady's anomaly; OPT: 9 faults (best, not implementable); LRU: 12 faults | Stack algorithms (OPT, LRU): no Belady's |
| M5 | File: 7 attributes; 6 operations; open file table | Sequential, Direct (random), Index-based access |
| M5 | Directories: Single, Two-level, Tree (most common), Acyclic, General | Acyclic: dangling pointer → reference count |
| M5 | Mounting: attach FS to mount point; verify valid FS; note in directory | File sharing: owner+group; NFS; UNIX/Session semantics |
| M5 | Contiguous: ext frag, no growth; Linked: no direct access (FAT); Indexed: inode | UNIX inode: 12 direct + single/double/triple indirect |

---

*Compiled from: Jan 2026 paper · Jun/Jul 2025 paper · Model Question Paper | BCS654B — Fundamentals of Operating Systems | 6th Semester VTU*
